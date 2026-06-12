# Research: sources/linux/drivers/regulator/lp8788-ldo.c

## Purpose
This platform-driver pair registers LP8788 DLDO and ALDO regulators. It covers twelve digital LDOs and ten analog LDOs, with mixed table-based and fixed-voltage rails plus optional external enable GPIO routing.

## Important APIs/Data Structures
`struct lp8788_ldo` stores parent MFD pointer, descriptor, regulator device, and optional enable GPIO. Descriptor arrays `lp8788_dldo_desc[]` and `lp8788_aldo_desc[]` define voltage tables, fixed voltages, vsel registers, enable registers, and masks. `lp8788_config_ldo_enable_mode()` maps specific LDO IDs to external enable selector bits.

## Control Flow
The module registers two platform drivers, one for DLDOs and one for ALDOs. Each probe allocates state, configures external enable mode if applicable, passes `ena_gpiod` when present, and registers the selected descriptor. Enable time reads each rail's timestep register and multiplies the encoded delay by 32 microseconds.

## Dependencies
The driver depends on the LP8788 MFD parent, parent regmap, LP8788 platform data, GPIO descriptors, and regulator framework helpers. Platform device names are `LP8788_DEV_DLDO` and `LP8788_DEV_ALDO`.

## Integration Points
Parent platform data supplies `dldo_data[]` and `aldo_data[]`. Optional GPIOs named `"enable"` are indexed by LP8788 external enable IDs and handed to the regulator core. Descriptor IDs align DLDO and ALDO platform IDs with table indexes.

## Risks
The source contains a FIXME questioning default GPIO mode for external enables. If no GPIO is present, the driver clears the enable selector bit to use default register enable mode. Several voltage tables repeat terminal values for reserved selectors, so constraints should avoid ambiguous choices.

## Test/Build Signals
Build requires LP8788 MFD and GPIO APIs. Runtime tests should confirm both platform drivers register, DLDO/ALDO ID offsets are correct, fixed rails list one voltage, external enable GPIOs are transferred safely, and enable-time register decoding works across all 22 rails.
