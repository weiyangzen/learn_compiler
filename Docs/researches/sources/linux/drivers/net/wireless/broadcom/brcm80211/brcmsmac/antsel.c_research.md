# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/antsel.c

## Purpose
This file implements board-level antenna selection for brcmsmac. It detects supported antenna switch topologies, maintains default/current antenna configurations, converts between driver antenna config, ucode MIMO antenna patterns, and compact antenna IDs, and programs default TX/RX antenna selections into shared memory.

## Important APIs/Data Structures
The file uses `struct antsel_info` and `struct brcms_antselcfg` from broader brcmsmac types. Static conversion tables map 2x3 and 2x4 antenna patterns to IDs and vice versa. Public APIs are `brcms_c_antsel_attach()`, `brcms_c_antsel_detach()`, `brcms_c_antsel_init()`, `brcms_c_antsel_antcfg_get()`, and `brcms_c_antsel_antsel2id()`.

## Control Flow
Attach reads SROM antenna switch and antenna availability data, selects `ANTSEL_2x3`, `ANTSEL_2x4`, or unavailable mode, informs the low driver with `brcms_b_antsel_type_set()`, and initializes automatic/default antenna configs. Init writes default TX/RX MIMO antenna selections into ucode shared memory. TX code asks `brcms_c_antsel_antcfg_get()` for primary/fallback antenna configs, optionally converting selected IDs when auto mode is active. TX status can convert returned MIMO antenna bits back to an ID.

## Dependencies
It depends on mac80211 types, brcmsmac main/hardware structures, SSB SPROM board data, PHY shim/low-driver hooks, shared-memory offsets from D11 definitions, and brcms debug logging.

## Integration Points
Antenna selection plugs into board attach/init and TX descriptor generation. It writes `M_MIMO_ANTSEL_TXDFLT` and `M_MIMO_ANTSEL_RXDFLT` shared memory and is consulted by AMPDU TX status through `brcms_c_antsel_antsel2id()`.

## Risks
SROM interpretation is board-specific; invalid antenna availability is logged and falls back to disabled auto selection. Conversion tables encode hardware wiring assumptions and must match ucode expectations. Auto-selection flags share bits with antenna config values, so masking mistakes can select invalid antenna patterns.

## Test/Build Signals
Build validates dependencies on SPROM and shared-memory symbols. Runtime tests need boards with 2x3, 2x4, and no antenna diversity, checking attach logs, default shared-memory programming, TX descriptor antenna values, and TX status antenna ID conversion.
