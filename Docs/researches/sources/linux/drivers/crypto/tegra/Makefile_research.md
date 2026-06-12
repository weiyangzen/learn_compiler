# Research: sources/linux/drivers/crypto/tegra/Makefile

## Purpose
Defines how the Tegra Security Engine crypto driver is assembled when `CONFIG_CRYPTO_DEV_TEGRA` is enabled.

## Important APIs/Data Structures
- `tegra-se-objs := tegra-se-key.o tegra-se-main.o`: common module core shared by the Tegra SE driver.
- `tegra-se-y += tegra-se-aes.o` and `tegra-se-y += tegra-se-hash.o`: append AES/AEAD/CMAC and hash/HMAC support objects into the same module.
- `obj-$(CONFIG_CRYPTO_DEV_TEGRA) += tegra-se.o`: Kbuild entry point that emits the final module or built-in object.

## Control Flow
- Kbuild reads this file during configuration/build generation.
- If `CONFIG_CRYPTO_DEV_TEGRA` is enabled, it links `tegra-se.o` from the common key-management and host1x glue code plus the AES and hash algorithm files.
- Runtime behavior is then provided by the linked object files; this Makefile only controls composition.

## Dependencies
- Linux Kbuild syntax and the `CONFIG_CRYPTO_DEV_TEGRA` symbol defined elsewhere in the kernel tree.
- Source files `tegra-se-key.c`, `tegra-se-main.c`, `tegra-se-aes.c`, and `tegra-se-hash.c`.

## Integration Points
- Controls whether the Tegra Security Engine driver becomes available to the kernel image/module loader.
- Expresses that key handling and host1x/platform integration are always present when either AES or hash support is built.

## Risks
- Removing or renaming one object here can silently drop algorithm families from the module even if the source still exists.
- Misordered or incomplete object lists can cause unresolved symbols across the split source files.

## Test/Build Signals
- The main signal is build success or linker failure for `tegra-se.o`.
- Functional runtime coverage depends on whether the resulting module registers both AES and hash algorithms during probe.
