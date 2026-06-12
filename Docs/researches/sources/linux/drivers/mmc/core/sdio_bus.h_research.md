# Research: sources/linux/drivers/mmc/core/sdio_bus.h

## Purpose
`sdio_bus.h` declares the internal SDIO bus and function-device management APIs used by the SDIO attach code and core bus registration code.

## Important APIs/data structures
It forward-declares `struct mmc_card` and `struct sdio_func`, and declares `sdio_alloc_func()`, `sdio_add_func()`, `sdio_remove_func()`, `sdio_register_bus()`, and `sdio_unregister_bus()`.

## Control flow
The header contains no implementation. Its APIs support the sequence: allocate a function object while the card is being initialized, add it to the driver model after the card device exists, and remove it during error handling or card removal.

## Dependencies
There are no external includes beyond the guard; concrete definitions are supplied by including C files. The functions are implemented by `sdio_bus.c` and consumed primarily by `sdio.c`.

## Integration points
This header is the local boundary between SDIO card discovery and the Linux SDIO function bus. It also lets MMC core initialization register/unregister the SDIO bus.

## Risks
The API split assumes callers understand function-device lifetime. `sdio_remove_func()` must be valid both for devices already added and for earlier error paths, so callers should not replace it with raw device-core calls.

## Test/build signals
Compilation of `sdio.c` and `sdio_bus.c` is the primary signal. Runtime validation is visible through successful SDIO function enumeration and cleanup on attach failures.
