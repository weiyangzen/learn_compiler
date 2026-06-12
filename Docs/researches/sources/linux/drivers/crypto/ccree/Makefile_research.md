# Research: sources/linux/drivers/crypto/ccree/Makefile

## Purpose
Defines how the ARM CryptoCell (`ccree`) driver is built within the kernel tree. This file is purely build metadata, but it is the authoritative statement of which source units participate in the driver under different Kconfig combinations.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_CCREE) := ccree.o` declares the aggregate object built when the CryptoCell driver is enabled.
- `ccree-y := ...` lists the always-linked component objects: driver core, buffer manager, request manager, cipher, hash, AEAD, and SRAM manager.
- Conditional lists append optional objects for `CONFIG_CRYPTO_FIPS`, `CONFIG_DEBUG_FS`, and `CONFIG_PM`.

## Control Flow
- Kbuild assembles `ccree.o` from the listed component objects whenever `CONFIG_CRYPTO_DEV_CCREE` is enabled.
- Optional build features extend that object with FIPS support, debugfs support, and power-management code according to configuration.

## Dependencies
- Depends entirely on Kconfig symbols rather than runtime APIs in this file.
- Implicitly ties the final object composition to the presence of the named `.c` files in the same directory.

## Integration Points
- Participates in the kernel build system, not the runtime PSP/CCP stack in this work item.
- Acts as the entry point for the `drivers/crypto/ccree` subdirectory into Kbuild.

## Risks
- Build-only risk: stale file names or mismatched Kconfig assumptions would break linking or silently omit functionality.
- Optional object selection means runtime capabilities can vary notably across kernels even when the base driver is enabled.

## Test/Build Signals
- This file is itself a build signal: it shows that `ccree` has optional FIPS, debugfs, and PM variants that should be validated in at least one enabled build each if those configs matter.
- There are no tests or runtime hooks here; correctness is observed through successful Kbuild object composition and downstream feature availability.
