# Research: sources/linux/drivers/net/wireless/microchip/wilc1000/wlan_cfg.h

## Purpose
This header declares the WILC configuration cache data structures and the WID frame encoding/decoding APIs implemented by `wlan_cfg.c`. It is the narrow interface between the WLAN core config transaction path and the firmware WID parser/cache.

## Important APIs/Data Structures
`struct wilc_cfg_byte`, `struct wilc_cfg_hword`, `struct wilc_cfg_word`, and `struct wilc_cfg_str` map WID IDs to cached values. `struct wilc_cfg_str_vals` owns fixed storage for firmware version, MAC address, and association response strings. `struct wilc_cfg` groups all cache tables. Declared APIs cover WID set/get serialization, cached value extraction, RX indication, initialization, and deinitialization.

## Control Flow
The header defines no executable logic. Callers allocate and initialize `struct wilc_cfg` with `wilc_wlan_cfg_init()`, build config frames through `wilc_wlan_cfg_set_wid()` or `wilc_wlan_cfg_get_wid()`, parse replies with `wilc_wlan_cfg_indicate_rx()`, and copy cached values with `wilc_wlan_cfg_get_val()`.

## Dependencies
It forward-declares `struct wilc` and relies on WID IDs/types from `wlan_if.h` in users. It depends on the common WILC object embedding a `struct wilc_cfg` and on `struct wilc_cfg_rsp` from `wlan.h` for response metadata.

## Integration Points
`wlan.c` includes this header to implement `wilc_wlan_cfg_set()`, `wilc_wlan_cfg_get()`, and `wilc_send_config_pkt()`. `wlan_cfg.c` includes it for structure definitions. Higher-level cfg80211 code indirectly uses it when issuing firmware configuration commands.

## Risks
The cache tables are raw pointer arrays that must be initialized before config responses are parsed and freed exactly once on cleanup. Fixed string buffers create implicit maximums for firmware version, MAC address, and association response. Buffer-size arguments are caller enforced; the header itself provides no static type safety for WID value lengths.

## Test/Build Signals
Build signals are compile-time agreement between `wlan_cfg.c`, `wlan.c`, and the `struct wilc` definition. Runtime signals include successful config cache allocation, no NULL cache dereferences during response parsing, and correct value lengths returned from `wilc_wlan_cfg_get_val()`.
