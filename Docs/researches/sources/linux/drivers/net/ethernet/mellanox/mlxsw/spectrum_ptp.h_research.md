# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/spectrum_ptp.h

## Purpose
This header declares Spectrum PTP clock, state, packet handling, hardware timestamp configuration, timestamp info, shaper, and stats interfaces. It also provides no-op or fallback inline stubs when PTP clock support is not reachable in the build.

## Important APIs/Data Structures
- Forward declarations: `struct mlxsw_sp`, `struct mlxsw_sp_port`, and `struct mlxsw_sp_ptp_clock`.
- Spectrum-1 declarations include clock init/fini, PTP init/fini, receive/transmitted handling, asynchronous timestamp delivery, hwtstamp get/set, shaper work, ts-info, and stats count/string/data functions.
- Spectrum-2 declarations include clock init/fini, PTP init/fini, receive/transmitted handling, hwtstamp get/set, and ts-info.
- Stub section returns `NULL` or `-EOPNOTSUPP`, drops transmitted SKBs, or passes received SKBs to the normal RX listener when PTP is disabled.
- Spectrum-2 shaper/stats helpers are always inline no-ops returning zero because this generation does not expose the Spectrum-1 shaper/stat behavior.

## Control Flow
When `CONFIG_PTP_1588_CLOCK` is reachable, users link against implementations in `spectrum_ptp.c`. Otherwise, callers can still compile: RX packets bypass timestamping, TX timestamp SKBs are freed, hwtstamp configuration is rejected, clocks/states are absent, and stats report zero entries.

## Dependencies
The header includes Linux device and rhashtable headers and relies on surrounding Spectrum headers for call-site visibility of SKB, workqueue, hwtstamp, and ethtool timestamp types.

## Integration Points
- Main driver and port code call these functions through generation-specific operation tables or direct hooks.
- RX/TX trap handlers use the receive/transmitted functions.
- Port hwtstamp ioctl/netlink paths call get/set.
- Ettool stats paths call generation-specific stats helpers.

## Risks
- PTP-disabled stubs intentionally drop TX timestamp SKBs and pass RX packets without timestamping; callers must not assume a clock exists.
- Spectrum-1 has an extra asynchronous `got_timestamp` entry point not present for Spectrum-2.
- Some inline stubs reference helpers such as `mlxsw_sp_rx_listener_no_mark_func()` and `dev_kfree_skb_any()`, so include ordering in users must make those declarations visible.

## Test/Build Signals
- Compile both with and without reachable `CONFIG_PTP_1588_CLOCK`.
- Runtime tests should verify that PTP-disabled builds reject hwtstamp configuration and preserve normal RX delivery.
