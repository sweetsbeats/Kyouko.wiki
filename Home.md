Welcome to the Kyouko-bot wiki!

# How to set up your JSON file

In order for kyouko to work properly, you need to set up a very simple JSON file with the correct structure, so the bot can find and pull the information.
```json
{
    "token" : "",
    "weatherToken" : "",
    "lobbyName" : "",
    "password" : "",
    "OJServerSnowflake" : "",
    "logToText" : true   
}
```
Everything is pretty self explanatory, however it should be noted that the token is not optional and is something you must get yourself from the discord developer page, and also if one does not wish to keep text file logs of the bot's interactions it can be disabled by changing the value field to "false". This file must be named "data.json".
