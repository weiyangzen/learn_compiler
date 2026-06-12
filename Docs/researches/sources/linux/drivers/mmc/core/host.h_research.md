# Research: sources/linux/drivers/mmc/core/host.h

## Purpose
Declares private host-management and retuning helpers for the MMC core and provides compact capability/timing predicates used across core files.

## Important APIs/Data Structures
- Host class registration prototypes: `mmc_register_host_class()` and `mmc_unregister_host_class()`.
- Retuning prototypes and inline helpers manage hold/release, pause/unpause, forced recheck, and retune-state clearing.
- Capability predicates include `mmc_host_can_cmd23()`, `mmc_host_can_done_complete()`, `mmc_host_can_access_boot()`, and `mmc_host_can_uhs()`.
- Timing predicates include `mmc_card_hs200()`, `mmc_card_ddr52()`, `mmc_card_hs400()`, `mmc_card_hs400es()`, and `mmc_card_sd_express()`.

## Control Flow
The header does not execute standalone logic beyond inline state mutations and predicates. Request paths use retune helpers to defer or trigger tuning, block/protocol code checks capability predicates, and bus/card logging uses timing predicates to describe active transfer modes.

## Dependencies
Includes public `<linux/mmc/host.h>`, which provides `struct mmc_host`, `struct mmc_card`, capability bits, and timing constants.

## Integration Points
Included by `host.c`, `core.c`, `bus.c`, `debugfs.c`, and block/protocol code. It is a private MMC core header rather than a host-driver public API.

## Risks
Inline retune helpers directly mutate counters and flags in `struct mmc_host`; incorrect call balancing can leave retuning permanently held or forced. Timing predicates reflect current `host->ios`, so callers must ensure card and host state are valid.

## Test/Build Signals
Compilation of MMC core files validates the inline helpers and prototypes. Runtime signs include balanced retune hold/release counts, correct mode labels for HS200/HS400/SD Express, and correct block behavior when CMD23 or boot partition access is unavailable.
