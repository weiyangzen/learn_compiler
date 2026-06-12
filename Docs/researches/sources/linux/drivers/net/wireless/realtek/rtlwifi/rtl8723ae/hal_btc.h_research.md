# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8723ae/hal_btc.h

## Purpose
This header declares RTL8723AE-specific Bluetooth coexistence constants, C2H event definitions, traffic/profile enums, and policy-engine entry points.

## Important APIs/Data Structures
- BT TX/RX counter thresholds classify Bluetooth activity levels.
- TDMA, PTA, penalty-rate-adaptive, RF-corner, queue-packet, and TX-power constants parameterize policy actions.
- `struct c2h_evt_hdr` describes firmware-to-host event headers.
- Enums define BT traffic profiles, BT spec versions, BT info states, and RTL8723E C2H event ids including BT RSSI, BT operation mode, and BT info.
- Prototypes expose chip-specific all-off functions, main coexistence execution, BT-DM application, C2H handling, media status notification, and LPS entry cleanup.

## Control Flow
The header itself has no runtime flow. Its constants and prototypes are consumed by `hal_btc.c`, `hal_bt_coexist.c`, and `dm.c` to classify C2H data and call the policy engine.

## Dependencies
It includes `../wifi.h`, `btc.h`, and `hal_bt_coexist.h`, so it depends on base rtlwifi types and the shared coexistence state-bit contract.

## Integration Points
`dm.c` includes this header to call `rtl8723e_dm_bt_coexist_8723`. Firmware C2H handlers and media-status paths use the declared event ids and APIs. The all-off entry point integrates with power-save transitions.

## Risks
Thresholds and enum ids must match firmware reports and policy logic. If C2H ids drift from firmware, BT activity is misclassified. Policy constants are used as raw command/register values, so semantic mistakes have immediate hardware effects.

## Test/Build Signals
Compile/link success validates prototypes and shared structures. Runtime validation includes correct C2H event decoding, policy selection, and coexistence shutdown on LPS/IPS transitions.
