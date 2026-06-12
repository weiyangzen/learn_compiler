# Research: sources/linux/drivers/mmc/core/core.h

## Purpose
Defines the private MMC core interface shared by protocol attach code, host management, block I/O, bus code, debugfs, and power/reset helpers.

## Important APIs/Data Structures
- `struct mmc_bus_ops` describes per-card/protocol operations for remove, detect, suspend/resume, runtime PM, alive checks, shutdown, reset, cache, and undervoltage handling.
- Prototypes cover bus attachment, OF child lookup, power/signal setup, voltage selection, host start/stop/rescan, attach paths, request APIs, erase/discard helpers, host claiming, and card GPT alternatives.
- Inline helpers include `mmc_delay()`, `mmc_claim_host()`, `mmc_pre_req()`, `mmc_post_req()`, `mmc_cache_enabled()`, `mmc_flush_cache()`, and sector division/modulo wrappers.

## Control Flow
The header defines how the rest of the MMC core calls into `core.c` and protocol-specific implementations. Host lifecycle code starts/stops rescans through these prototypes, block code claims the host and issues erase/request helpers, and protocol code installs `mmc_bus_ops` when a card type has been attached.

## Dependencies
Includes delay and scheduler headers and forward-declares MMC core structures. Implementations are spread across the listed `core.c`, `debugfs.c`, and other MMC core files outside this work item.

## Integration Points
Included by nearly every private MMC core translation unit. It is the contract between generic core code and card-type-specific bus handlers (`mmc`, `sd`, `sdio`, UHS-II), plus consumers such as the block layer.

## Risks
`struct mmc_bus_ops` is central; adding or changing callbacks can break PM, removal, cache flush, reset, and undervoltage behavior across all card types. Inline helpers assume `host->ops` or `host->bus_ops` callbacks exist where appropriate, so callers must enforce valid lifecycle states.

## Test/Build Signals
Compilation of `mmc_core` validates prototypes and callback users. Runtime validation comes from successful card attach/detach, request submission, suspend/resume, cache flush, debugfs optional stubs when `CONFIG_DEBUG_FS=n`, and block erase/discard operations.
