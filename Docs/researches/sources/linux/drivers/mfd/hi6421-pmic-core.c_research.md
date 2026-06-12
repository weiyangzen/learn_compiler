# Research: sources/linux/drivers/mfd/hi6421-pmic-core.c

## Purpose
This file is the MMIO MFD core for HiSilicon Hi6421 and Hi6421v530 PMIC variants. It maps the PMIC register window, creates a regmap, applies Hi6421 over-current debounce setup, selects the correct regulator child, and registers MFD children.

## Important APIs/Data Structures
- `hi6421_regmap_config` defines 32-bit register addresses, 4-byte stride, 8-bit values, and the max bus address.
- `hi6421_devs` and `hi6421v530_devs` select the regulator child name for each variant.
- `of_hi6421_pmic_match` maps compatibles to `enum hi6421_type`.
- `hi6421_pmic_probe()` performs the complete platform-device initialization.

## Control Flow
Probe obtains the match-data type, allocates `struct hi6421_pmic`, maps the MMIO resource, initializes an MMIO regmap, stores driver data, selects variant-specific child cells, and for Hi6421 programs over-current debounce and debounce enable bits. It then calls `devm_mfd_add_devices()` to add the regulator child.

## Dependencies
- Platform resources, OF/device property match data, MMIO regmap with optional clock helper, MFD core, and `linux/mfd/hi6421-pmic.h`.

## Integration Points
- Device tree compatibles `hisilicon,hi6421-pmic` and `hisilicon,hi6421v530-pmic`.
- Child regulator drivers bind to `hi6421-regulator` or `hi6421v530-regulator`.
- Regmap is stored in `struct hi6421_pmic` for child access through parent driver data.

## Risks
- Variant selection changes both child name and hardware setup; wrong compatible can skip required debounce programming or load the wrong regulator driver.
- The over-current debounce update ignores the return value, so a failed write may not abort probe.
- No IRQ support is configured in this core, so children must not assume parent IRQ resources.

## Test/Build Signals
- Build signal is platform driver `hi6421_pmic`.
- Runtime validation should confirm regmap initialization and the correct regulator child name for each compatible.
- Hardware tests should verify over-current debounce behavior on Hi6421.
