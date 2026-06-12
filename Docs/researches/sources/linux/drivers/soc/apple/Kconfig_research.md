# Research: sources/linux/drivers/soc/apple/Kconfig

## Purpose
Defines Apple SoC driver configuration options for mailbox IPC, RTKit protocol support, SART DMA filtering, and hardware tunables.

## Important APIs/data structures
Configuration symbols are `APPLE_MAILBOX`, `APPLE_RTKIT`, `APPLE_SART`, and `APPLE_TUNABLE`. `APPLE_RTKIT` depends on `APPLE_MAILBOX`; mailbox depends on PM; SART and tunable are available for Apple architectures or compile testing.

## Control flow
Kconfig exposes the Apple SoC menu only when `ARCH_APPLE || COMPILE_TEST` is true. It applies dependency constraints and help text used by configuration frontends.

## Dependencies
Depends on Kconfig architecture symbols, PM support for mailbox, and the mailbox option for RTKit.

## Integration points
The symbols map to object selection in `drivers/soc/apple/Makefile` and control availability of exported Apple SoC helper libraries to client drivers.

## Risks
Incorrect dependency changes can break Apple platform builds or expose code on unsupported compile-test targets. RTKit must remain tied to mailbox because it directly uses the local mailbox API.

## Test/build signals
Apple defconfigs and `COMPILE_TEST` builds with each symbol enabled are the primary signals.
