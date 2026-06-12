# Research: sources/linux/drivers/net/ethernet/hisilicon/hns/hns_dsaf_misc.h

## Purpose

This header declares the miscellaneous DSAF helper interface and constants for CPLD LED control, SFP status offsets, and LED bit fields. It exposes the misc operation factory and fwnode-to-platform-device lookup used by DSAF and MAC initialization.

## Important APIs/Data Structures

- `hns_misc_op_get()` returns a populated `struct dsaf_misc_op` for the active firmware model.
- `hns_dsaf_find_platform_device()` resolves a `struct platform_device` from a firmware node.
- LED constants define CPLD default/on values and DSAF LED bit positions for speed, link, data, and anchor/identify state.
- `MAC_SFP_PORT_OFFSET` identifies the CPLD register offset used for SFP presence checks.

## Control Flow

- `hns_dsaf_main.c` calls `hns_misc_op_get()` during device configuration and stores the resulting callback table.
- `hns_dsaf_mac.c` uses `hns_dsaf_find_platform_device()` during ACPI PHY registration to find an MDIO platform device.
- The LED and SFP constants are consumed by the OF and ACPI implementations in `hns_dsaf_misc.c`.

## Dependencies

- Includes OF, OF address, and platform-device kernel headers.
- Includes `hns_dsaf_mac.h`, which provides `struct hns_mac_cb`, `struct dsaf_device`, and the `struct dsaf_misc_op` declaration through the DSAF/MAC header chain.

## Integration Points

- This header is the public entry point from DSAF/MAC code into the misc implementation file.
- LED constants align `hns_set_led_opt()` and `hns_cpld_led_set_id()` flows with the platform-specific CPLD/DSM implementations.
- Platform-device lookup supports ACPI MDIO integration in the MAC layer.

## Risks

- The declaration of `hns_dsaf_find_platform_device()` is split across two lines, so mechanical parsing tools need to handle that style.
- Constants here must match CPLD/firmware register layout; incorrect bit positions would produce wrong LED behavior.
- The include chain is broad for a small helper header because it depends on MAC/DSAF type definitions.

## Test/Build Signals

- Build signal: files including this header must see prototypes for misc operation creation and fwnode platform lookup.
- LED signal: LED state changes in `hns_dsaf_misc.c` should use the bit masks and defaults defined here.
- Firmware signal: ACPI PHY registration should successfully resolve a platform device for a valid MDIO fwnode.
