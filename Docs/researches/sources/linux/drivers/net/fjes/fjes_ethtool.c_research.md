# Research: sources/linux/drivers/net/fjes/fjes_ethtool.c

## Purpose

This file implements ethtool operations for the fjes network driver. It exposes driver identity, synthetic link settings, aggregate and per-endpoint statistics, register dumps, and firmware/device trace buffer dump controls.

## Important APIs/Data Structures

- `fjes_set_ethtool_ops` assigns the static `fjes_ethtool_ops` table to the netdev.
- `struct fjes_stats` plus `fjes_gstrings_stats[]` describe adapter-level statistic names and offsets.
- `fjes_get_ethtool_stats`, `fjes_get_strings`, and `fjes_get_sset_count` export adapter and per-endpoint counters.
- `fjes_get_regs_len` and `fjes_get_regs` return a fixed register snapshot layout based on `fjes_regs.h` offsets.
- `fjes_set_dump`, `fjes_get_dump_flag`, and `fjes_get_dump_data` control and read the hardware debug trace buffer.

## Control Flow

- During netdev setup, `fjes_set_ethtool_ops` installs this table.
- Stats requests first read the aggregate `adapter->stats64` fields listed in `fjes_gstrings_stats`, then append 14 endpoint counters for every non-local endpoint.
- String requests emit matching names, including endpoint-index-prefixed counters.
- Register requests zero a 37-word buffer and fill selected information, device control, command control, and interrupt control registers via `rd32`.
- Dump control with a nonzero flag starts debug mode under `hw_info.lock`; a zero flag stops debug mode, and dump-data copies the vmalloc trace buffer.

## Dependencies

- Linux ethtool, netdevice, platform-device, and vmalloc headers.
- Driver state from `fjes.h`, hardware command helpers from `fjes_hw.c`, and register definitions/macros from `fjes_regs.h`.
- Global `fjes_driver_name`, `fjes_driver_version`, and `struct fjes_hw` trace/debug fields.

## Integration Points

- `fjes_main.c` installs these operations during `fjes_netdev_setup`.
- `fjes_hw.c` performs the actual start/stop debug commands and owns the trace buffer copied by `get_dump_data`.
- Register dumping reads the same memory-mapped register block used by the hardware command path.
- Statistics reflect counters updated in TX, RX, IRQ, zone update, share/unshare, and error paths.

## Risks

- `FJES_STATS_LEN` depends on `netdev_priv(netdev)` and `hw->max_epid`; it must match the number of names and values emitted.
- The adapter stat entry named `tx_bytes` uses the offset `stats64.rx_bytes`, which looks suspicious and can report the wrong aggregate byte counter.
- Register dump indices are a driver-defined ABI for diagnostics; changing order or length can break tooling expectations.
- Debug mode transitions depend on `hw_info.lock`; missing the lock around hardware debug commands would race other command-buffer users.

## Test/Build Signals

- Build signal: `struct ethtool_ops` fields used here must match the target kernel API.
- Runtime signal: `ethtool -i`, `ethtool -S`, `ethtool -d`, and dump operations should return consistent data for a registered fjes netdev.
- Debug signal: enabling a dump flag should call `fjes_hw_start_debug`, expose a nonzero dump length, and disabling should clear `hw->debug_mode`.
- Failure signal: mismatched stats count/string count, incorrect `tx_bytes`, register read faults, or `-EPERM` dump results when a trace buffer exists point at this file.
