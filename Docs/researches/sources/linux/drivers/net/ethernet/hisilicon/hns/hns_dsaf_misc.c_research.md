# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_misc.c

## Purpose

This file implements platform-specific miscellaneous operations for HNS DSAF. It abstracts OF/syscon versus ACPI DSM behavior for resets, CPLD LEDs, locate LEDs, PHY-interface discovery, SFP presence, serdes loopback, and firmware platform-device lookup.

## Important APIs/Data Structures

- `hns_misc_op_get()` allocates and fills a `struct dsaf_misc_op` with OF or ACPI implementations.
- `hns_dsaf_find_platform_device()` looks up a platform device by fwnode, used by ACPI MDIO/PHY discovery in the MAC layer.
- Reset helpers include DSAF reset, XGE/GE soft reset, PPE per-port reset, and PPE common reset variants.
- LED helpers include normal link/activity LED control, reset, and locate/identify LED control.
- PHY/SFP helpers include `hns_mac_get_phy_if()`, `hns_mac_get_phy_if_acpi()`, `hns_mac_get_sfp_prsnt()`, and `hns_mac_get_sfp_prsnt_acpi()`.
- Serdes loopback is handled by register/syscon access for OF and ACPI DSM calls for ACPI platforms.

## Control Flow

- OF paths write directly to subsystem-control registers through a syscon regmap if present, otherwise through the mapped `sc_base`.
- ACPI paths package integer arguments and call `acpi_evaluate_dsm()` or `acpi_evaluate_dsm_typed()` with the HNS DSAF DSM GUID and operation indexes.
- LED update writes CPLD/syscon bits for OF systems, preserving the locate anchor bit when link goes down; ACPI systems delegate LED state to firmware DSM calls.
- Reset operations choose request or de-request registers based on the `dereset` boolean and account for DSAF version, debug mode, port reset offsets, and reset-field offsets.
- PHY-interface discovery reads subsystem mode bits for OF or requests the port type from ACPI firmware.
- Serdes loopback selects a lane based on MAC id and writes the loopback bit either via serdes syscon or mapped serdes base; v2 may first select hilink access.

## Dependencies

- `hns_dsaf_mac.h`, `hns_dsaf_misc.h`, `hns_dsaf_ppe.h`, and `hns_dsaf_reg.h` for DSAF/MAC state, misc constants, and register definitions.
- Kernel ACPI DSM APIs, GUID handling, regmap/syscon access, platform bus lookup, and fwnode helpers.
- `struct dsaf_device` and `struct hns_mac_cb` fields populated during DSAF/MAC configuration.

## Integration Points

- `hns_dsaf_get_cfg()` calls `hns_misc_op_get()` and stores the returned operations in `dsaf_dev->misc_op`.
- MAC initialization uses `get_phy_if`, LED reset, and SFP/CPLD fields supplied by these operations.
- GMAC/XGMAC reset/init paths use `ge_srst`, `xge_srst`, and PPE reset hooks through `misc_op`.
- AE loopback and LED callbacks route to `cfg_serdes_loopback`, `cpld_set_led`, and `cpld_set_led_id`.
- ACPI MAC PHY registration uses `hns_dsaf_find_platform_device()` to locate an MDIO platform device.

## Risks

- ACPI DSM calls return opaque objects; missing firmware methods are logged and often converted into warnings or `-ENODEV`/`-ENOTSUPP`.
- Reset register bit patterns contain version- and mode-specific constants; wrong offsets can reset the wrong hardware block.
- OF LED control requires `cpld_ctrl`; missing CPLD regmap disables or errors LED operations depending on the path.
- Serdes lane mapping is fixed by MAC id and assumes the hardware topology encoded in the local `lane_id` table.
- `hns_ppe_com_srst()` intentionally returns early for non-OF devices, while other ACPI reset hooks use DSM calls.

## Test/Build Signals

- Build signal: `hns_misc_op_get()` must fill every callback declared in `struct dsaf_misc_op` for OF and ACPI platforms.
- Firmware signal: OF systems need usable syscon or mapped subsystem resources; ACPI systems need the expected DSM GUID operations.
- Reset signal: MAC/PPE/DSAF init should see reset request/de-request operations complete without touching invalid port ids.
- LED signal: identify LED states should accept only `HNAE_LED_ACTIVE` and `HNAE_LED_INACTIVE`; invalid states return `-EINVAL`.
- Loopback signal: serdes loopback should update the selected lane register or return an ACPI DSM error.
