# Research: sources/linux/drivers/crypto/nx/Makefile

## Purpose
Maps NX config symbols to concrete kernel objects and groups related source files into the encryption and compression modules.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_NX_ENCRYPT) += nx-crypto.o`: builds the encryption module.
- `nx-crypto-objs := ...`: aggregates the core registration file and per-algorithm AES/SHA implementations.
- `nx-crypto-$(CONFIG_DEBUG_FS) += nx_debugfs.o`: conditionally includes debugfs support.
- `obj-$(CONFIG_CRYPTO_DEV_NX_COMPRESS_PSERIES)` and `obj-$(CONFIG_CRYPTO_DEV_NX_COMPRESS_POWERNV)`: build platform-specific compression modules plus shared `nx-compress.o`.
- `nx-compress-objs := nx-842.o`: shared 842 wrapper logic.

## Control Flow
- Kbuild resolves config symbols from `Kconfig`, then expands object lists here into module link units.
- Encryption builds as one linked module from `nx.o` plus per-algorithm source files.
- Compression links the generic 842 wrapper with exactly one or more platform backends.

## Dependencies
- Entirely driven by Kbuild and config symbols from `Kconfig`.
- `CONFIG_DEBUG_FS` affects whether `nx_debugfs.c` participates in the final binary.

## Integration Points
- Defines the source-level composition of module names advertised in help text and used by the kernel build system.
- Shows that `nx-842.c` is not standalone; it is always linked behind a platform backend object that supplies `struct nx842_driver`.

## Risks
- Incorrect object grouping would silently break symbol resolution between shared wrappers (`nx-842.c`) and platform backends.
- Debug-only instrumentation is compiled in conditionally; research or debugging assumptions must check `CONFIG_DEBUG_FS`.

## Test/Build Signals
- Strongest signal is module composition: `nx-crypto.o`, `nx-compress-pseries.o`, and `nx-compress-powernv.o`.
- No direct tests; successful linkage validates that exported symbols across these files still match.
