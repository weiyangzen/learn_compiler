# Research: sources/linux/drivers/reset/spacemit/Makefile

## Purpose
Maps SpacemiT reset Kconfig symbols to object files.

## Important APIs/Data Structures
The build variables add `reset-spacemit-common.o`, `reset-spacemit-k1.o`, and `reset-spacemit-k3.o` based on their corresponding `CONFIG_RESET_SPACEMIT_*` symbols.

## Control Flow
Kbuild includes the common object when `CONFIG_RESET_SPACEMIT_COMMON` is enabled and includes the K1 or K3 objects when the SoC-specific symbols are enabled.

## Dependencies
Depends on the Kconfig symbols defined in the same directory. The K1/K3 object files depend on the common object through symbol import and Kconfig selection.

## Integration Points
This Makefile integrates SpacemiT reset support into the Linux drivers/reset build.

## Risks
If the common object is not selected with a SoC object, unresolved references to `spacemit_reset_probe()` would occur; Kconfig is intended to prevent that.

## Test/Build Signals
Build verification is checking that enabling K1 or K3 compiles both the SoC object and the common object.
