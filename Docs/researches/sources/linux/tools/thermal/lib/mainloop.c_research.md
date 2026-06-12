# Research: sources/linux/tools/thermal/lib/mainloop.c

## Purpose
This file implements a small epoll-based event loop for thermal tools. It lets tools register file descriptors with callbacks and run until timeout, callback request, or explicit exit.

## Important APIs/Data Structures
Public APIs are `mainloop()`, `mainloop_add()`, `mainloop_del()`, `mainloop_init()`, `mainloop_exit()`, and `mainloop_fini()`. Internal state includes static `epfd`, `exit_mainloop`, and `struct mainloop_data` containing callback, data pointer, and fd.

## Control Flow
`mainloop_init()` creates the epoll fd. `mainloop_add()` allocates callback metadata and registers `EPOLLIN`. `mainloop()` waits for events, invokes callbacks, exits on callback return greater than zero, timeout, or `mainloop_exit()`. `mainloop_del()` removes an fd, and `mainloop_fini()` closes the epoll fd.

## Dependencies
It depends on epoll, errno, signal-safe flag storage, malloc/free, and callback types from `mainloop.h`. Logging is included but not materially used in the current body.

## Integration Points
`thermal-engine` registers the thermal netlink fd, while `thermometer` registers timerfds and signalfds. This library is exported through `thermal-tools.h`.

## Risks
`mainloop_del()` does not free the allocated `mainloop_data`, creating a leak on deletion. `mainloop_fini()` does not reset `epfd`, and callback data ownership is entirely external. The loop treats `epoll_wait()` returning zero as normal exit.

## Test/Build Signals
Successful runtime behavior is callbacks firing for registered fds and clean loop exit on timers/signals/events. Build success depends on epoll availability and callback signature alignment.
