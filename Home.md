`'use strict';`

`const ViberBot = require('viber-bot').Bot;`
`const BotEvents = require('viber-bot').Events;`
`const TextMessage = require('viber-bot').Message.Text;`
`const UrlMessage = require('viber-bot').Message.Url;`

`const winston = require('winston');`
`const toYAML = require('winston-console-formatter');`
`require('dotenv').config();`

`var request = require('request');`

`function createLogger() {`
    `const logger = new winston.Logger({`
        `level: "debug" // We recommend using the debug level for development`
    `});`

    `logger.add(winston.transports.Console, toYAML.config());`
    `return logger;`
`}`

`function say(response, message) {`
    `response.send(new TextMessage(message),stateWaitingForType());`
`}`

`function say2(response, message) {`
    `response.send(new UrlMessage(message),stateWaitingForType());`
`}`

`function stateWaitingForType() {`
    `var state = {`
        `type: 'waiting'`
    `}`
    `return (state);`
`}`

`function checkUrlAvailability(botResponse, urlToCheck, tracking_data) {`
	`console.log('this is the tracking data: ' + JSON.stringify(tracking_data));`


	`if (tracking_data['type'] == 'waiting'){`
		`say(botResponse, 'ok');`
	`}`

    `if (urlToCheck === '') {`
        `say(botResponse, 'I need a URL to check');`
        `return;`
    `}`

    `//say(botResponse, 'One second...Let me check!');`

    `var url = urlToCheck.replace(/^http:\/\//, '');`
    `request('http://isup.me/' + url, function(error, requestResponse, body) {`
        `if (error || requestResponse.statusCode !== 200) {`
            `say(botResponse, 'Something is wrong with isup.me.');`
            `return;`
        `}`

        `if (!error && requestResponse.statusCode === 200) {`
            `if (body.search('is up') !== -1) {`
                `//say(botResponse, 'Hooray! ' + urlToCheck + '. looks good to me.');`
                `say2(botResponse, 'http://google.com')`
            `} else if (body.search('Huh') !== -1) {`
                `say(botResponse, 'Hmmmmm ' + urlToCheck + '. does not look like a website to me. Typo? please follow the format `test.com`');`
            `} else if (body.search('down from here') !== -1) {`
                `say(botResponse, 'Oh no! ' + urlToCheck + '. is broken.');`
            `} else {`
                `say(botResponse, 'Snap...Something is wrong with isup.me.');`
            `}`
        `}`
    `})`
`}`

`const logger = createLogger();`

`// Creating the bot with access token, name and avatar`
`const bot = new ViberBot(logger, {`
    `authToken: '4595c25a4830ce10-c6b557acf28a0b27-19e483d17c3efc7c', // Learn how to get your access token at developers.viber.com`
    `name: "Group vote dev",`
    `avatar: "https://raw.githubusercontent.com/devrelv/drop/master/151-icon.png" // Just a placeholder avatar to display the user`
`});`

`// The user will get those messages on first registration`
`bot.onSubscribe(response => {`
    `say(response, `Hi there ${response.userProfile.name}. I am ${bot.name}! Feel free to ask me if a web site is down for everyone or just you. Just send me a name of a website and I'll do the rest!`);`
`});`

`bot.on(BotEvents.MESSAGE_RECEIVED, (message, response) => {`
    `// This sample bot can answer only text messages, let's make sure the user is aware of that.`
    `if (!(message instanceof TextMessage)) {`
        `say(response, `Sorry. I can only understand text messages.`);`
    `}`
`});`

`bot.onTextMessage(/./, (message, response) => {`
    `checkUrlAvailability(response, message.text, message.trackingData);`
`});`

`if (process.env.NOW_URL || process.env.HEROKU_URL) {`
    `const http = require('http');`
    `const port = process.env.PORT || 8080;`

    `http.createServer(bot.middleware()).listen(port, () => bot.setWebhook(process.env.NOW_URL || process.env.HEROKU_URL));`
`} else {`
    `logger.debug('Could not find the now.sh/Heroku environment variables. Please make sure you followed readme guide.');`
`}`
