# Research: sources/linux/drivers/mmc/core/debugfs.c

## Purpose
Provides debugfs observability and tuning hooks for MMC hosts and cards. It exposes current bus I/O settings, editable capability masks, clock control, error statistics, card state/quirks, and optional request fault injection.

## Important APIs/Data Structures
- `mmc_add_host_debugfs()` and `mmc_remove_host_debugfs()` create/remove per-host debugfs trees.
- `mmc_add_card_debugfs()` and `mmc_remove_card_debugfs()` manage per-card debugfs subdirectories.
- `mmc_ios_show()` formats `struct mmc_ios` state.
- Debugfs attributes expose `clock`, `caps`, `caps2`, `err_state`, and `err_stats`.
- Under `CONFIG_FAIL_MMC_REQUEST`, `fail_request` seeds `host->fail_mmc_request`.

## Control Flow
When a host is added, the core creates a debugfs directory named after the host and populates files. Reads display current I/O state and error counters. Writes to `clock` claim the host and call `mmc_set_clock()`. Writes to `caps`/`caps2` are limited to allowed mutable bits. Writes to `err_stats` reset error counters. When a card is added, a subdirectory is created with read-only `state` and `quirks`; removal recursively deletes the relevant tree.

## Dependencies
Depends on debugfs, seq_file, module parameters, optional fault injection, public MMC card/host/mmc/sd headers, private core/card/host headers, and MMC operation helpers for host clock changes.

## Integration Points
Called from `host.c` during host add/remove and from `bus.c` during card add/remove. Block debugfs entries add additional files under `card->debugfs_root`.

## Risks
Capability mutation through debugfs can create configurations not validated by normal probe paths, so it is primarily a debugging interface. `clock` writes affect live hardware and must claim the host correctly. Fault injection can deliberately corrupt request behavior and should not be enabled in production testing unless intended.

## Test/Build Signals
With `CONFIG_DEBUG_FS=y`, host directories should contain `ios`, `caps`, `caps2`, `clock`, `err_state`, and `err_stats`; card directories should contain `state` and `quirks`. With `CONFIG_DEBUG_FS=n`, callers compile against stubs from `core.h`. Fault injection files appear only with `CONFIG_FAIL_MMC_REQUEST`.
