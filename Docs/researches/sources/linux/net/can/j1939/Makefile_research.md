# Research: sources/linux/net/can/j1939/Makefile

## Purpose
This Makefile wires the SAE J1939 implementation into the kernel build. It defines the composite object used when `CONFIG_CAN_J1939` is enabled.

## Important APIs/data structures
- `obj-$(CONFIG_CAN_J1939) += can-j1939.o` makes the composite object conditional on Kconfig.
- `can-j1939-objs` lists the implementation objects: `address-claim.o`, `bus.o`, `main.o`, `socket.o`, and `transport.o`.

## Control flow
There is no runtime flow. During build, Kbuild combines the listed objects into `can-j1939.o`.

## Dependencies
This Makefile depends on `CONFIG_CAN_J1939` from the local Kconfig and on the listed source files compiling against PF_CAN and J1939 headers.

## Integration points
`main.o` supplies module init/exit and protocol registration. `socket.o`, `bus.o`, and `address-claim.o` provide core functionality in this subset, while `transport.o` is part of the composite object even though it is outside this work item.

## Risks
The Makefile includes `transport.o`, so changing interfaces in the listed files can break an object outside this research subset. Missing any listed object prevents the composite module from linking.

## Test/build signals
Build signals are successful generation of `can-j1939.o` and resolution of cross-object symbols declared in `j1939-priv.h`, including transport symbols supplied by `transport.o`.
