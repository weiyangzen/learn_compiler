# Research: sources/linux/include/uapi/linux/kcm.h

## Purpose
`kcm.h` defines UAPI structures and socket ioctl numbers for Kernel Connection Multiplexor control. It lets user space attach TCP sockets to KCM sockets, detach them, and clone KCM endpoints.

## Important APIs/Data Structures
Structures are `kcm_attach`, `kcm_unattach`, and `kcm_clone`, each carrying file descriptors and flags/results for the relevant operation. Ioctls are `SIOCKCMATTACH`, `SIOCKCMUNATTACH`, and `SIOCKCMCLONE`. Socket protocol and receive-control constants include `KCMPROTO_CONNECTED` and `KCM_RECV_DISABLE`.

## Control Flow
User space creates or opens sockets, attaches a lower TCP socket to a KCM socket with `kcm_attach`, optionally clones KCM sockets, and detaches lower sockets when done. The kernel multiplexor then handles message-oriented receive/send behavior over attached connections.

## Dependencies
The header depends on socket ioctl constants such as `SIOCPROTOPRIVATE` from the broader socket include environment.

## Integration Points
It integrates with the KCM network protocol family, TCP sockets used as lower transports, and applications that want message multiplexing in the kernel.

## Risks
The ABI passes file descriptors and flags, so lifetime and ownership must be clear. KCM availability is kernel-configuration dependent, and misuse can detach or clone the wrong socket endpoint.

## Test/Build Signals
Build tests should compile ioctl users with socket headers. Runtime tests should attach a valid TCP socket, verify message transfer through KCM, test detach behavior, and confirm expected errors when KCM support is unavailable.
