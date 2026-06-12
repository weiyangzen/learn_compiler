# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/config.h

## Purpose

This header defines firmware configuration payloads for DQA enablement, TX antenna configuration, calibration control, PHY configuration, PHY-specific filters, and DC/DC tuning flags.

## Important APIs/data structures

- `struct iwl_dqa_enable_cmd` selects the firmware command queue for DQA mode.
- `struct iwl_tx_ant_cfg_cmd` carries the valid antenna bitmap.
- `struct iwl_calib_ctrl` and `enum iwl_calib_cfg` describe enabled calibration flow and event triggers.
- `struct iwl_phy_specific_cfg` carries per-chain predefined PHY filter IDs.
- `struct iwl_phy_cfg_cmd_v1` and `struct iwl_phy_cfg_cmd_v3` define versioned PHY configuration commands.
- `enum iwl_dc2dc_config_id` names DC/DC configuration flags.

## Control flow

Callers assemble these structures during firmware initialization and PHY setup. Calibration bitmaps are selected from driver capabilities and firmware requirements, then embedded in PHY configuration commands. Firmware API version determines whether v1 PHY config or v3 with `phy_specific_cfg` is sent.

## Dependencies

The header relies on firmware PHY configuration enums declared elsewhere, endian kernel types, and command IDs from `commands.h`. ACPI PHY filter loading fills `struct iwl_phy_specific_cfg`.

## Integration points

Firmware startup, NVM/PHY initialization, ACPI WPFC filter loading, and antenna configuration command senders consume these definitions. Calibration selection interacts with init-uCode and runtime-uCode flows.

## Risks

Calibration bitmaps are firmware ABI values; enabling an unsupported calibration or omitting a required one can break bring-up. PHY filter IDs loaded from platform firmware must be validated before being copied into `iwl_phy_specific_cfg`. Version mismatch between v1 and v3 PHY config changes command size.

## Test/build signals

Build signals include successful compilation of PHY initialization and ACPI filter code. Runtime signals include accepted `PHY_CONFIGURATION_CMD`, valid TX antenna configuration, calibration completion notifications, and no firmware errors on devices using WPFC filters.
