# Research: sources/linux/drivers/staging/rtl8723bs/include/rtl8723b_cmd.h

## Purpose
Defines RTL8723B firmware H2C command IDs, command-payload bit setters, and high-level firmware command helper declarations.

## Important APIs/Data Structures
The H2C enum covers common commands, power-save commands, dynamic-mechanism commands, Bluetooth coexistence commands, WoWLAN/offload commands, and reset TSF. Payload macros set reserved-page locations, media status reports, keep-alive parameters, disconnect decision parameters, power mode, PS tuning, MACID rate configuration, RSSI settings, AP TX report requests, BT TX power, BT MP operations, and BT firmware patch fields. Functions include `rtl8723b_set_FwPwrMode_cmd`, `rtl8723b_set_FwJoinBssRpt_cmd`, `rtl8723b_set_rssi_cmd`, `rtl8723b_Add_RateATid`, `rtl8723b_set_FwMacIdConfig_cmd`, `rtl8723b_set_FwMediaStatusRpt_cmd`, reserved-page downloads, IPS power-mode command, and `FillH2CCmd8723B`.

## Control Flow
Driver policy code builds small byte buffers with the `SET_8723B_H2CCMD_*` macros, then sends them to firmware through `FillH2CCmd8723B` or higher-level helpers. MLME changes, power-mode transitions, rate updates, RSSI changes, and BT coexistence events all become H2C messages.

## Dependencies
Relies on endian bitfield macros such as `SET_BITS_TO_LE_1BYTE`, `SET_BITS_TO_LE_1BYTE_8BIT`, and `SET_BITS_TO_LE_2BYTE`, plus `struct adapter`.

## Integration Points
Sits beneath `rtw_cmd.h` and `hal_intf.h` H2C interfaces, and above firmware mailbox/register handling from `rtl8723b_hal.h`/`rtl8723b_spec.h`. It also integrates with power control, MLME, and BT coexistence paths.

## Risks
Payload setters encode byte offsets and bit widths manually; any mismatch with firmware ABI produces hard-to-debug behavior. Command IDs are firmware contracts. Reserved-page layout must match downloaded frame placement.

## Test/Build Signals
Runtime signals include firmware accepting power-mode changes, join reports, MACID rate masks, reserved-page downloads, and BT coexistence commands. Build signals require all bitfield macros and helper implementations.
