# Research: sources/linux/net/can/j1939/Kconfig

## Purpose
This Kconfig file declares the SAE J1939 CAN protocol option. It makes in-kernel J1939 socket support selectable when the CAN subsystem is enabled.

## Important APIs/data structures
- `config CAN_J1939` is a tristate option named "SAE J1939".
- `depends on CAN` ensures the PF_CAN core is available.
- The help text identifies supported protocol areas: SAE J1939-21 data link/transport and SAE J1939-81 network management.

## Control flow
There is no runtime control flow. Build configuration selects whether the J1939 objects are built in, built as a module, or omitted.

## Dependencies
The only explicit dependency is `CAN`. The selected implementation relies on the PF_CAN core and the J1939 source files built by the local Makefile.

## Integration points
The symbol `CONFIG_CAN_J1939` is consumed by `sources/linux/net/can/j1939/Makefile` to build `can-j1939.o`. The resulting module registers the `CAN_J1939` PF_CAN protocol at runtime.

## Risks
If `CAN` is disabled, this protocol is unavailable. The help text is intentionally short, so build users must infer socket behavior from the implementation or external uapi headers.

## Test/build signals
Build signals are visible through `CONFIG_CAN_J1939=y` or `m`, creation of `can-j1939.o`, and successful compilation of the listed J1939 objects when CAN is enabled.
