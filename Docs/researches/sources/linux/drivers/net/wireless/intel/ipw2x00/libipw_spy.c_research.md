# Research: sources/linux/drivers/net/wireless/intel/ipw2x00/libipw_spy.c

## Purpose
`libipw_spy.c` implements legacy Wireless Extensions spy support for `libipw`. It lets users configure a small list of MAC addresses, read signal-quality observations for those addresses, configure low/high thresholds, and receive threshold-crossing events.

## Important APIs/Data Structures
Exported functions are `ipw_wx_set_spy()`, `ipw_wx_get_spy()`, `ipw_wx_set_thrspy()`, `ipw_wx_get_thrspy()`, and `libipw_spy_update()`. The file operates on `struct iw_spy_data`, `struct iw_quality`, `struct iw_thrspy`, and `struct libipw_device.spy_data`. `get_spydata()` returns spy storage only when `ieee->spy_enabled` is true.

## Control Flow
Set-spy disables `spy_number`, uses memory barriers while copying addresses and clearing stats, then re-enables the configured count. Get-spy copies addresses and stats into the Wireless Extensions buffer and clears update flags. Threshold setters/getters store low/high `iw_quality` values. `libipw_spy_update()` scans configured addresses for a match, updates its stats, and emits `SIOCGIWTHRSPY` events only when crossing low/high thresholds with simple hysteresis.

## Dependencies
This file depends on netdevice private data containing `struct libipw_device`, Wireless Extensions types/events, Ethernet address helpers, memory barriers, and `libipw.h`.

## Integration Points
`libipw_rx.c` calls `libipw_spy_update()` with RX stats when spy monitoring is enabled. Driver Wireless Extension handler tables can expose the set/get functions. User space consumes spy data and threshold events via Wireless Extensions ioctls/events.

## Risks
The implementation intentionally avoids locks for update speed and relies on rtnl serialization plus memory barriers during configuration. It supports only the fixed-size `IW_MAX_SPY` array. `get_spydata()` returns unsupported unless the driver explicitly enables spy support. Threshold comparison uses only `wstats->level`, so other quality fields do not affect event generation.

## Test/Build Signals
Build signals include Wireless Extensions support. Runtime signals include successful `iwspy` address configuration, updated stats after matching frames, cleared update flags after reads, threshold events on low/high crossings, and `-EOPNOTSUPP` when spy support is not enabled.
