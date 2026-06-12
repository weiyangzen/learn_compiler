# Research: sources/linux/drivers/crypto/amlogic/Kconfig

## Purpose
Defines the configuration surface for the Amlogic GXL crypto offloader and its optional debug-statistics mode.

## Important APIs/Data Structures
- `config CRYPTO_DEV_AMLOGIC_GXL`: main driver enable for the GXL cryptographic offloader.
- `select CRYPTO_SKCIPHER`, `CRYPTO_ENGINE`, `CRYPTO_ECB`, `CRYPTO_CBC`, `CRYPTO_AES`: the functional dependencies pulled in automatically.
- `config CRYPTO_DEV_AMLOGIC_GXL_DEBUG`: optional debugfs-backed stats collection.

## Control Flow
Kconfig controls whether the driver sources are built and whether debug code paths are compiled. Enabling the main symbol makes the module or built-in object available; enabling the debug symbol adds request/fallback counters and `/sys/kernel/debug/gxl-crypto/stats` support described in the help text.

## Dependencies
Requires `HAS_IOMEM` and defaults to module on `ARCH_MESON`. The debug option depends on both the main driver symbol and `DEBUG_FS`.

## Integration Points
- Drives the Amlogic Makefile object inclusion.
- Matches `#ifdef CONFIG_CRYPTO_DEV_AMLOGIC_GXL_DEBUG` blocks in `amlogic-gxl-core.c`, `amlogic-gxl-cipher.c`, and `amlogic-gxl.h`.

## Risks
Because this driver selects only AES ECB/CBC skcipher support, users may over-assume feature breadth if Kconfig help is not kept accurate. Debug mode changes runtime observability and tiny amounts of overhead, so stale help text or mismatched debugfs paths would confuse validation.

## Test/Build Signals
Kconfig itself is a build signal: enabling the main symbol should produce the `amlogic-gxl-crypto` module, and enabling debug should expose the documented debugfs stats file. The selected dependencies ensure Crypto API building blocks are present without requiring manual user selection.
