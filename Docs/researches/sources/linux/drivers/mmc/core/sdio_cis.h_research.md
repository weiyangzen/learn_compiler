# Research: sources/linux/drivers/mmc/core/sdio_cis.h

## Purpose
`sdio_cis.h` declares the internal SDIO CIS read/free helpers used during SDIO card and function initialization.

## Important APIs/data structures
It declares `sdio_read_common_cis()`, `sdio_free_common_cis()`, `sdio_read_func_cis()`, and `sdio_free_func_cis()`, with forward declarations for `struct mmc_card` and `struct sdio_func`.

## Control flow
The header encodes the two-phase CIS lifecycle: read common card CIS, read per-function CIS while linking or inheriting common information, then free common and per-function tuple allocations during card/function teardown.

## Dependencies
The header has no includes and depends on including files to provide concrete MMC/SDIO structures. The implementation depends on SDIO CMD52 access from `sdio_ops.c`.

## Integration points
`sdio.c` uses the read helpers during enumeration. `sdio_bus.c` uses the free helper in function release. The card teardown path frees common CIS through this API.

## Risks
Incorrect ownership assumptions can double-free or leak tuple lists because function CIS may reference common CIS tuples. Callers should use the paired free helpers instead of manually walking tuple lists.

## Test/build signals
Compile users of the header and validate SDIO card removal after successful and failed function initialization. Memory debugging can confirm tuple allocations are released once.
