# Research: sources/linux/tools/thermal/lib/mainloop.h

## Purpose
This header declares the thermal-tools epoll mainloop interface and callback type.

## Important APIs/Data Structures
It defines `mainloop_callback_t` as `int (*)(int fd, void *data)` and declares `mainloop()`, `mainloop_add()`, `mainloop_del()`, `mainloop_exit()`, `mainloop_init()`, and `mainloop_fini()`.

## Control Flow
There is no runtime control flow in the header. The callback return convention is defined by implementation: positive return exits the loop.

## Dependencies
The header has no external includes. Implementations and callers provide system fd types implicitly as `int`.

## Integration Points
Included by `thermal-tools.h` and used by thermal-engine and thermometer to multiplex netlink, timer, and signal events.

## Risks
The header does not document ownership of callback data or allocated internal nodes. Callers need implementation knowledge to understand callback return semantics.

## Test/Build Signals
Build success confirms callback signatures match users. Runtime signals are event callbacks firing through `mainloop_add()`.
