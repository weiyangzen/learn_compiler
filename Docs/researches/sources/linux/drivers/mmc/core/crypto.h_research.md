# Research: sources/linux/drivers/mmc/core/crypto.h

## Purpose
Declares the MMC inline crypto helper interface and provides no-op stubs when crypto support is disabled.

## Important APIs/Data Structures
- Forward declarations for `struct mmc_host`, `struct mmc_queue_req`, and `struct request_queue`.
- Enabled prototypes: `mmc_crypto_set_initial_state()`, `mmc_crypto_setup_queue()`, and `mmc_crypto_prepare_req()`.
- Disabled stubs compile callers without conditional code when `CONFIG_MMC_CRYPTO=n`.

## Control Flow
There is no runtime flow in the header. At compile time, `CONFIG_MMC_CRYPTO` selects either real function declarations backed by `crypto.c` or inline empty functions.

## Dependencies
Depends on the Kconfig symbol `CONFIG_MMC_CRYPTO`. Callers provide the concrete MMC host, queue request, and block queue definitions.

## Integration Points
Included by `core.c`, `host.c`, `block.c`, and queue preparation code. It lets common MMC paths call crypto hooks regardless of whether inline encryption was compiled in.

## Risks
The no-op stubs make disabled crypto silent by design; tests must ensure expected configs actually enable `CONFIG_MMC_CRYPTO`. Prototype changes must stay synchronized with `crypto.c` and all callers.

## Test/Build Signals
Build with `CONFIG_MMC_CRYPTO=y` should compile and link `crypto.o`; build with it disabled should still compile all callers through stubs. Runtime crypto behavior should only appear on hosts advertising `MMC_CAP2_CRYPTO`.
