# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/btcoexist/rtl_btc.h

## Purpose

This header declares the rtlwifi-facing Bluetooth coexistence wrapper API. It lets chipset drivers initialize/deinitialize coexistence contexts, forward Wi-Fi lifecycle events, query coexistence decisions, and obtain the `struct rtl_btc_ops` operation table.

## Important APIs/Data Structures

- Initialization and teardown declarations include `rtl_btc_init_variables()`, `rtl_btc_init_variables_wifi_only()`, `rtl_btc_deinit_variables()`, and `rtl_btc_init_hal_vars()`.
- Hardware/lifecycle hooks include power-on, hardware config, IPS/LPS, scan, connect, media status, periodical, halt, special packet, BT info, and band-switch notifications.
- Query helpers include limited DIG, EDCA turbo disable, BT disabled state, LPS/RPWM values, BT-controlled LPS flags, and AMPDU config.
- Hardware programming getters expose BT existence, BT type, antenna count, single antenna path, and package type.
- `mgnt_link_status_query()` exposes rtlwifi link status as `enum rt_media_status`.

## Control Flow

- The header does not implement logic. It defines the function surface used by rtlwifi core and chip modules to notify the coexistence subsystem.
- Callers typically initialize variables, initialize hardware config, then call notify functions as Wi-Fi power, scan, connection, media, BT info, and periodic events occur.
- `rtl_btc_get_ops_pointer()` is the indirection point for drivers that consume a table of function pointers rather than direct calls.

## Dependencies

- Includes `halbt_precomp.h`, which provides coexistence types and rtlwifi definitions used by prototypes.
- Requires `struct rtl_priv`, `struct seq_file`, `enum rt_media_status`, and `struct rtl_btc_ops` declarations to be available through included headers.

## Integration Points

- Implemented by `rtl_btc.c`.
- Consumed by rtlwifi driver code that needs Bluetooth coexistence operations without depending on chip-specific coexistence files directly.
- The declared hardware-programming getters bridge efuse/board data into the shared coexistence layer.

## Risks

- Prototype mismatch with `rtl_btc.c` or `struct rtl_btc_ops` members would break operation table setup.
- Several functions accept raw `u8` action/type values whose meanings come from shared enums; wrong caller values can route to incorrect coexistence states.
- The header exposes both coexistence and Wi-Fi-only paths, so callers must choose the path matching the allocated context.

## Test/Build Signals

- Build signal: modules including this header should resolve all `rtl_btc_*` APIs and the exported ops pointer without implicit declarations.
- Runtime signal: operation-table users should be able to call the functions in the expected driver lifecycle order and observe matching shared coexistence counters.
