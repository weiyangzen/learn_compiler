# Research: sources/linux/include/uapi/linux/eventpoll.h

## Purpose
This header defines the epoll UAPI: creation flags, control opcodes, event masks, event payload layout, and ioctls for epoll busy-poll parameters.

## Important APIs/Data Structures
Important constants include `EPOLL_CLOEXEC`, `EPOLL_CTL_ADD`, `EPOLL_CTL_DEL`, `EPOLL_CTL_MOD`, poll masks such as `EPOLLIN`, `EPOLLOUT`, `EPOLLERR`, and mode flags such as `EPOLLET`, `EPOLLONESHOT`, `EPOLLWAKEUP`, and `EPOLLEXCLUSIVE`. `struct epoll_event` carries `events` and user `data`; it is packed on x86-64 to match 32-bit layout. `struct epoll_params` carries busy-poll tuning, and `EPIOCSPARAMS`/`EPIOCGPARAMS` expose it through ioctls.

## Control Flow
The header models epoll lifecycle flow: create an epoll fd, add/modify/delete watched fds using opcodes, receive `struct epoll_event` records from wait syscalls, and optionally tune busy polling through ioctls.

## Dependencies
It includes `linux/fcntl.h` for `O_CLOEXEC` and `linux/types.h` for fixed-width UAPI types and `__poll_t`.

## Integration Points
This is consumed by libc, event loops, network servers, io_uring recursion detection, power-management aware applications, and drivers that expose pollable file descriptors.

## Risks
Structure packing is architecture-sensitive. Changing `struct epoll_event` alignment would break compat syscalls. Some high bits are behavior modifiers rather than readiness events, so decoders must not treat all bits as simple readiness masks.

## Test/Build Signals
Compilation of epoll consumers validates types. Runtime tests should cover add/modify/delete, edge-triggered and oneshot behavior, exclusive wakeups, close-on-exec, and `EPIOC*PARAMS` ioctl round trips.
