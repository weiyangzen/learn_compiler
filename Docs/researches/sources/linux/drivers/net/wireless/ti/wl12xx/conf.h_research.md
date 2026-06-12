# Research: sources/linux/drivers/net/wireless/ti/wl12xx/conf.h

## Purpose
`conf.h` defines wl12xx private configuration structures and Soft Gemini coexistence parameter indexes used by the wl12xx default configuration.

## Important APIs/Data Structures
Key structures are `struct wl12xx_conf_rf`, holding per-channel TX power compensation arrays, and `struct wl12xx_priv_conf`, which combines RF config with wl127x memory settings. The `enum wl12xx_sg_params` enumerates many Bluetooth/WLAN coexistence configuration slots.

## Control Flow
The header has no executable flow. The enum indexes are used as array positions in `wl12xx_conf.sg.params` in `main.c`.

## Dependencies
It depends on shared wlcore configuration types such as `struct conf_memory_settings`, available through consuming source includes. It defines array lengths consumed by `cmd.h` and `cmd.c`.

## Integration Points
`main.c` initializes `wl12xx_conf` and `wl12xx_default_priv_conf` using these definitions. `cmd.c` copies RF compensation arrays into extended radio parameter commands.

## Risks
The enum values are positional ABI/policy inputs to firmware configuration. Inserting or reordering entries changes the meaning of `sg.params` defaults. The file documents several TODO values, so some entries have unclear semantics.

## Test/Build Signals
Build catches array bound and type mismatches. Runtime signals include successful coexistence configuration, radio parameter upload, and stable behavior when Bluetooth coexistence scenarios are active.
