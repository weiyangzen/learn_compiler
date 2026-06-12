# Research: sources/linux/drivers/mmc/core/sd.h

## Purpose
`sd.h` is the internal declaration point for SD-memory-card core helpers shared by the SD and SDIO-combo initialization code. It keeps SD-specific setup and register decode APIs available without exposing them as public UAPI.

## Important APIs/data structures
The header declares `extern const struct device_type sd_type` and functions for CID/CSD/SCR handling, write-protect detection, card setup, maximum clock selection, and high-speed switching: `mmc_sd_get_cid()`, `mmc_sd_get_csd()`, `mmc_decode_scr()`, `mmc_sd_get_ro()`, `mmc_decode_cid()`, `mmc_sd_setup_card()`, `mmc_sd_get_max_clock()`, and `mmc_sd_switch_hs()`. It forward-declares `struct mmc_host` and `struct mmc_card`.

## Control flow
The header does not implement control flow. Its declarations allow callers such as the SDIO combo path and UHS-II legacy initialization to reuse the SD card decode/setup sequence after lower-level command transport has selected and identified a card.

## Dependencies
It includes `<linux/types.h>` for fixed-width and boolean types. The concrete types are supplied by MMC core headers in the including translation units.

## Integration points
`sd_type` integrates with the Linux driver model for card device typing and sysfs groups. The declared helpers are consumed by SD attach logic, SDIO combo setup, and UHS-II legacy SD-TRAN initialization.

## Risks
Because this header exposes internal SD setup helpers, changes to prototypes affect multiple core paths. In particular, changing `mmc_sd_setup_card()` or `mmc_sd_get_cid()` semantics can break SDIO combo and UHS-II paths even if plain SD still compiles.

## Test/build signals
Build coverage comes from compiling the SD core, SDIO core, and UHS-II SD code together. Link errors around these symbols would indicate mismatches between `sd.h` and the implementation.
