# Research: sources/linux/drivers/mfd/hi6421-spmi-pmic.c

## Purpose
This file is the SPMI MFD core for the HiSilicon Hi6421v600 PMIC family. It creates an extended SPMI regmap and registers IRQ and regulator child devices.

## Important APIs/Data Structures
- `hi6421v600_devs` lists `hi6421v600-irq` and `hi6421v600-regulator` children.
- `regmap_config` uses 16-bit registers, 8-bit values, max register `0xffff`, and `fast_io`.
- `hi6421_spmi_pmic_probe()` initializes regmap and adds MFD children.
- `pmic_spmi_id_table` exposes the `hisilicon,hi6421-spmi` compatible.

## Control Flow
SPMI probe initializes `devm_regmap_init_spmi_ext()` for the device, stores the regmap as device driver data, then registers the two child cells with `devm_mfd_add_devices()`. Errors during child creation are logged and returned.

## Dependencies
- SPMI core, regmap SPMI extended access, MFD core, platform devices, and module infrastructure.

## Integration Points
- Child IRQ and regulator drivers retrieve the parent regmap from driver data.
- Device tree compatible `hisilicon,hi6421-spmi` binds this parent.
- The IRQ child is separate from this file, unlike PMIC cores that directly call `regmap_add_irq_chip()`.

## Risks
- All hardware access depends on extended SPMI regmap support; plain SPMI assumptions would be wrong.
- The parent exposes only child cells and does not validate chip identity in this file.
- Child probe ordering can matter because regulator behavior may depend on the IRQ child for events.

## Test/Build Signals
- Build signal is `module_spmi_driver(hi6421_spmi_pmic_driver)`.
- Runtime success is creation of `hi6421v600-irq` and `hi6421v600-regulator` children.
- Register read/write smoke tests through child drivers validate the SPMI regmap.
