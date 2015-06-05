#Problem Sketch with BungeeCord

##Stituation sketch.
![Image 1](https://docs.google.com/drawings/d/1kyvkPKaiYARZZe3_njkqdD0vmelg0VJ0FUXk1T9-EOo/pub?w=480&h=360)

Here we have 3 servers. Lobby, server1 and server2. As you see lobby doesn't has a player online.
This means that:
- Server1: Can only communicate with server2
- Server2: Can only communicate with server1

Lets say that server1 wants to send data to the lobby:

![](https://docs.google.com/drawings/d/1uouz4EoSGasOr02tReaK7WiVHKOd0EYW3N5Bj9l1ELs/pub?w=480&h=360)

You see this probably might take while.
##How we solve this problem.
![](https://docs.google.com/drawings/d/1yVbls6JLf5S_8fCy7png5G1tDfCrTcC9eXCTkDb5Ms4/pub?w=480&h=360)

This way every server has its own connection. And can freely communicate with any server.