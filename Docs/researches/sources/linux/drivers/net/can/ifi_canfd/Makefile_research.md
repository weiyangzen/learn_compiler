# Research: sources/linux/drivers/net/can/ifi_canfd/Makefile

## Purpose
This Makefile connects the IFI CAN FD Kconfig symbol to its driver object. It is the build glue for the `ifi_canfd.c` platform driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_CAN_IFI_CANFD) += ifi_canfd.o` is the sole build rule.
- The rule relies on Kbuild's `obj-*` convention: `y` links into built-in objects, `m` builds a loadable module, and empty omits the object.

## Control Flow
There is no imperative flow. During kernel build, Kbuild expands `CONFIG_CAN_IFI_CANFD`; if enabled, it compiles `ifi_canfd.c` into `ifi_canfd.o` and includes it in the appropriate built-in or module target.

## Dependencies
- Depends on `Kconfig` defining `CONFIG_CAN_IFI_CANFD`.
- Depends on `ifi_canfd.c` existing in the same directory and compiling against the active kernel configuration.
- Relies on parent Makefiles to descend into this directory.

## Integration Points
- Bridges `sources/linux/drivers/net/can/ifi_canfd/Kconfig` and `sources/linux/drivers/net/can/ifi_canfd/ifi_canfd.c`.
- Produces the module/object that registers the `ifi,canfd-1.0` platform driver.

## Risks
- A stale object name here would silently disconnect the Kconfig option from the implementation.
- Adding more source files later would require converting to a composite object rule; this Makefile currently assumes a single C source.

## Test/Build Signals
- With `CONFIG_CAN_IFI_CANFD=m`, the expected build artifact is `ifi_canfd.ko`.
- With `CONFIG_CAN_IFI_CANFD=y`, the object should be linked into the CAN driver built-in objects.
- `make M=drivers/net/can/ifi_canfd`-style builds should compile only `ifi_canfd.o` for this directory when the symbol is enabled.
