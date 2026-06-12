# Research: sources/linux/net/wireless/wext-proc.c

## Purpose

`wext-proc.c` implements `/proc/net/wireless`, the legacy text interface that reports Wireless Extensions statistics for each wireless-capable netdevice in a network namespace.

## Important APIs/Data Structures

- `wireless_seq_printf_stats()` formats one device's `struct iw_statistics`.
- `wireless_seq_ops` implements seq_file iteration over netdevices.
- `wext_proc_init()` creates the per-net `wireless` proc entry.
- `wext_proc_exit()` removes that entry.

## Control Flow

Opening `/proc/net/wireless` uses seq_file iteration. The start callback takes RTNL and returns a header token for position zero, then walks devices in the namespace. The show callback prints the fixed header or formats stats for a device. Stats come from `get_wireless_stats()`, but the file still displays wireless-capable devices with zeroed stats when no current stats are available. The stop callback releases RTNL.

## Dependencies

The file depends on procfs, seq_file, RTNL-protected netdevice iteration, `get_wireless_stats()` from `wext-core.c`, `struct iw_statistics`, and per-network namespace proc directories.

## Integration Points

The WEXT pernet setup calls `wext_proc_init()` and `wext_proc_exit()` for namespace lifecycle. The output mirrors old `/proc/net/dev` style formatting, so legacy monitoring tools can parse quality, level, noise, discard counters, missed beacons, and the `WIRELESS_EXT` ABI version.

## Risks

The interface is textual and ABI-sensitive: column changes can break old parsers. Reading stats clears `IW_QUAL_ALL_UPDATED` for non-null real stats, so proc reads have side effects on update flags. RTNL protects iteration, but stats callbacks still depend on driver behavior.

## Test/Build Signals

Build depends on WEXT proc integration in the wireless stack and procfs availability. Runtime checks include `/proc/net/wireless` existence per namespace, stable header formatting, showing cfg80211 or WEXT devices with null stats, and clearing updated quality flags after reads.
