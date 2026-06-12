# Research: sources/linux/tools/lib/thermal/thermal_nl.h

## Purpose
Private libthermal header defining the netlink handler object and low-level netlink helper declarations.

## Important APIs/Data Structures
`struct thermal_handler` stores ops plus command/event/sampling sockets and callbacks. `struct thermal_handler_param` passes handler and user arg into callbacks. Declares subscribe/unsubscribe/connect/disconnect/send functions.

## Control Flow
Header only; implementation modules allocate and fill a handler, then pass its socket/callback pairs to the low-level helpers.

## Dependencies
Includes libnl headers `netlink/netlink.h`, `netlink/genl/genl.h`, `netlink/genl/mngt.h`, and `netlink/genl/ctrl.h`.

## Integration Points
Included by all libthermal implementation files, not by external users.

## Risks
The private handler contains fields (`done`, `error`, `msg`) that are not used consistently in the listed implementation, which can confuse maintenance. The object has no explicit initialization helper beyond `thermal_init()`.

## Test/Build Signals
Build all thermal implementation files together and validate struct field expectations through init/exit tests.
