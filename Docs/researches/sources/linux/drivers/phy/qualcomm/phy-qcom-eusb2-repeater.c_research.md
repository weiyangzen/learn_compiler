# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-eusb2-repeater.c

## Purpose
This file implements the Qualcomm PMIC eUSB2 repeater as a generic PHY. It enables repeater supplies, writes PMIC-specific and board-specific tuning registers through the parent regmap, waits for repeater-ready status, and applies host/device mode workarounds.

## Important APIs/Data Structures
- `struct eusb2_repeater` stores device, parent regmap, generic PHY, regulators, match config, register base, and mode.
- `struct eusb2_repeater_cfg` supplies init tables and regulator names for each compatible.
- `struct eusb2_repeater_init_tbl_reg` represents register/value init table entries.
- `eusb2_repeater_ops` implements `.init`, `.exit`, and `.set_mode`.

## Control Flow
Probe gets match data, obtains the parent regmap, reads the `reg` offset as the base, initializes regulator bulk data from the config, creates the PHY, and registers a simple provider. Init enables regulators, enables the repeater, writes the match-data init table, applies optional device-tree tuning overrides, translates `qcom,squelch-detector-bp` values to register encodings, and polls `RPTR_OK`. Set-mode writes or clears forced 19.2 MHz clock controls for USB host/device mode. Exit disables regulators. Remove calls exit if driver state exists.

## Dependencies
The driver depends on generic PHY, platform devices, parent regmap access, regulator bulk APIs, OF properties, and match-data compatibles for PM8550B, PMIV0104, SMB2360, and SMB2370 repeaters.

## Integration Points
It is commonly paired with an eUSB2 PHY that treats the repeater as a PHY consumer/provider dependency. Tuning values can be supplied by board device tree and override the default PMIC table.

## Risks
`regmap_read_poll_timeout()` uses a very small timeout argument in this source, so readiness timing is hardware-sensitive. Remove unconditionally calls exit, which disables regulators even if init was never called by a consumer. Invalid squelch detector values are silently ignored.

## Test/Build Signals
Signals include successful parent regmap discovery, regulator acquisition, `RPTR_OK` polling success, mode-specific writes for host/device transitions, and build selection through `CONFIG_PHY_QCOM_EUSB2_REPEATER`.
