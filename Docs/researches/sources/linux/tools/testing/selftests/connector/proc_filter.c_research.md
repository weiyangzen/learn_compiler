# Research: sources/linux/tools/testing/selftests/connector/proc_filter.c

## Purpose
This program listens for process connector events over netlink and optionally uses the proc connector filter interface to request only nonzero-exit events. It is both a sample listener and a selftest target for connector filtering.

## Important APIs/Data Structures
Important functions are `send_message()`, `register_proc_netlink()`, `sigint()`, `handle_packet()`, `handle_events()`, and `main()`. It uses `struct nlmsghdr`, `struct cn_msg`, `struct proc_input`, `struct proc_event`, one epoll fd, and globals for the netlink socket, filter flag, event count, and last errno.

## Control Flow
`main()` parses optional `-f`, registers a NETLINK_CONNECTOR socket for proc events, then loops in `epoll_wait()` until SIGINT sets `interrupted`. Each received netlink message is decoded as a proc event and printed through kselftest logging. On exit, the program sends the matching ignore/unsubscribe message and closes descriptors.

## Dependencies
It depends on Linux connector UAPI headers, proc connector kernel support, netlink sockets, epoll, signals, and `kselftest.h`.

## Integration Points
The connector Makefile builds this as `proc_filter`. The program can run unfiltered or with `-f` to exercise `struct proc_input` filtering.

## Risks
The listener runs until interrupted, so automation must send SIGINT or otherwise control lifetime. It uses global descriptor state for cleanup. Runtime permission or kernel config restrictions can prevent binding/listening to proc connector groups.

## Test/Build Signals
Build success confirms connector headers are present. Runtime prints decoded events and `Done total count: N` on SIGINT. Socket, bind, send, epoll, or recv errors exit nonzero.
