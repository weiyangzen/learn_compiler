# Research: sources/linux/drivers/staging/nvec/Makefile

## Purpose
Maps NVEC Kconfig symbols to transport and child driver objects.

## Important APIs/Data Structures
Kbuild entries build `nvec.o`, `nvec_kbd.o`, `nvec_ps2.o`, `nvec_power.o`, and `nvec_paz00.o` based on their `CONFIG_*` options.

## Control Flow
When a symbol is enabled, Kbuild compiles and links the matching object into the kernel or module set.

## Dependencies
Relies on `Kconfig` for subsystem dependency checks and on the MFD parent to instantiate child platform devices.

## Integration Points
Connects the NVEC transport and child function sources to the Linux build.

## Risks
No runtime behavior. Build risk is only symbol/object mismatch; whitespace irregularities are cosmetic.

## Test/Build Signals
Enabling each NVEC option should produce the matching object with no unresolved references to `nvec_write_*` or notifier APIs.
