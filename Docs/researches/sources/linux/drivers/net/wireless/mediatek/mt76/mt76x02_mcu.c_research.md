# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x02_mcu.c

## Purpose
Shared MCU command helpers for mt76x02. It parses MCU responses, sends common commands, controls firmware functions/radio power, triggers calibrations, cleans up MCU state, and formats firmware version strings.

## Important APIs/Data Structures
Important APIs are `mt76x02_mcu_parse_response`, `mt76x02_mcu_msg_send`, `mt76x02_mcu_function_select`, `mt76x02_mcu_set_radio_state`, `mt76x02_mcu_calibrate`, `mt76x02_mcu_cleanup`, and `mt76x02_set_ethtool_fwver`.

## Control Flow
Message send delegates to mt76 MCU transport. Calibration and function/radio helpers build small packed command payloads and wait for responses. Cleanup sends radio-off and clears the MCU-running state. Response parsing validates command-done events and sequence matching.

## Dependencies
Depends on shared MCU command IDs, mt76 MCU transport callbacks installed by PCI or USB layers, sk_buff response data, and Linux string formatting for ethtool firmware version.

## Integration Points
PCI installs this sender directly; USB installs transport-specific send/read/write hooks while reusing response parsing and common command helpers. PHY start/channel calibration and shutdown paths call these helpers.

## Risks
Wrong sequence parsing or command payload layout causes silent firmware command failure. Cleanup assumes firmware is responsive unless removal/error paths intervene. Version formatting depends on firmware header validity already checked by loaders.

## Test/Build Signals
Build requires `mt76x02_mcu.h` and mt76 MCU helpers. Runtime signals are successful radio-on/off, calibration command completion, firmware version visible via ethtool, and no MCU timeout-driven watchdog resets.
