# Research: sources/linux/drivers/net/ethernet/hisilicon/hibmcge/hbg_ethtool.h

## Purpose
Declares HIBMCGE ethtool integration and provides offset-based helpers for updating and reading `struct hbg_stats`.

## Important APIs/Data Structures
Defines `HBG_STATS_FIELD_OFF`, `HBG_STATS_R`, and `HBG_STATS_U`. Exports `hbg_ethtool_set_ops` and `hbg_update_stats`.

## Control Flow
No runtime control flow. The macros allow table-driven stats code to address fields by offset, and the declarations expose stats refresh and ethtool ops installation.

## Dependencies
Depends on `struct hbg_stats`, `struct hbg_priv`, and `struct net_device` definitions visible through common headers in callers.

## Integration Points
Used by `hbg_ethtool.c`, `hbg_diagnose.c`, and `hbg_main.c`. It lets diagnostics reuse the same stats offset scheme as ethtool.

## Risks
Offset macros use raw pointer arithmetic and u64 casts; they require all referenced fields to be u64 stats fields and offsets to come from the same structure type.

## Test/Build Signals
Compiler coverage catches missing declarations. Runtime signals include correct stats values in ethtool and diagnose push payloads.
