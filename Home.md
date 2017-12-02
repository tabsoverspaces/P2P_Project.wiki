Welcome to the P2P_Project wiki!


The way I have imagined this software implemented is the following :

- Each peer in the network acts as both server and client
- When receiving messages, the application acts as a client
- When sending messages, the application acts as a server

The project description stated that the software needs to support only THREE peers, but I think it is doable, with some extra effort, to develop it for an arbitrary number of peers.

The way this would work :
- Server behavior : When sending a message, the software goes through all the peers in it's peer list, and forwards the message to everyone. ( Sending a message assumes that the peer CAN send messages, i.e. his listen-mode is off)
- Client behavior : When receiving a message, the software checks to see if the sender is already in the peer's peer list.
If it is, nothing. If it isn't, it adds the peer to the peer list. 