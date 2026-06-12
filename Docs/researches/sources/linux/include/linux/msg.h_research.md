# Research: sources/linux/include/linux/msg.h

## Purpose
`msg.h` declares the in-kernel representation of a System V message queue message.

## Important APIs/Data Structures
It includes list handling and UAPI SysV message definitions, and defines `struct msg_msg` with list linkage, message type, text size, chained segment pointer, LSM security pointer, and inline payload following the header.

## Control Flow
IPC code allocates a `msg_msg`, stores metadata and the first payload bytes after the structure, chains extra `msg_msgseg` segments if needed, links it into a queue, then unlinks and frees it on receive or queue destruction.

## Dependencies
It depends on `linux/list.h` and `uapi/linux/msg.h`. The segment type and allocation/free logic are provided by IPC implementation code.

## Integration Points
Used by SysV message queue send/receive paths, IPC namespace cleanup, and LSM security labeling for messages.

## Risks
Payload follows the struct immediately, so allocation sizing and copy lengths must be exact. Segment chaining and security pointer lifetime errors can cause leaks or use-after-free.

## Test/Build Signals
Build signals include SysV IPC compilation. Runtime signals include msgsnd/msgrcv tests, large-message segmentation, queue teardown, permissions, and LSM hook behavior.
