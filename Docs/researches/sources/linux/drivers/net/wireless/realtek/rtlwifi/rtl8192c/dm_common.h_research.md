# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192c/dm_common.h

## Purpose

`dm_common.h` declares the shared dynamic-management interface and constants for RTL8192C/8188C-family drivers. It exposes thresholds, feature flags, enum values, small antenna-switch state, and exported DM routines implemented in `dm_common.c`.

## Important APIs/Data Structures

Constants cover DIG control, OFDM/CCK swing table sizes, false-alarm thresholds, RSSI thresholds, TX high-power levels, DM implementation type, near-field TX power thresholds, dynamic feature flags, and RSSI source selection. Data types include `struct swat_t`, `enum tag_dynamic_init_gain_operation_type_definition`, `enum dm_1r_cca_e`, `enum dm_rf_e`, and `enum dm_sw_ant_switch_e`. Function prototypes cover DM init/watchdog, DIG writes, EDCA, TX-power tracking, rate-adaptive mask, RF saving, PHY calibrations, dynamic TX power, BT coexistence, and power-index backup/write/restore.

## Control Flow

The header has no runtime control flow. It defines the symbolic states that `dm_common.c` and dependent drivers use to branch between normal, power-save, high-power, BT coexistence, DIG, and RF-saving modes.

## Dependencies

It includes `wifi.h`, RTL8192CE `def.h` and `reg.h`, and `fw_common.h`. That means consumers inherit shared chip definitions and firmware command definitions in addition to DM declarations.

## Integration Points

Chip-specific watchdog setup includes this header to invoke shared DM behavior. RF transmit-power code uses TX high-power level constants. Firmware and PHY code are connected through shared declarations for calibration and command support.

## Risks

Threshold constants are policy baked into compile-time values. Changing them affects sensitivity, throughput, power, and BT coexistence across all users of the common module. The header exposes calibration prototypes implemented elsewhere, so build configuration must include matching PHY common code.

## Test/Build Signals

Compilation validates that all declared functions are defined somewhere in the linked common object or dependent chip modules. Runtime validation is the same as `dm_common.c`: watchdog execution, stable RF behavior, correct power adaptation, and BT coexistence response.
