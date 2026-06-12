# Research: sources/linux/drivers/regulator/lm363x-regulator.c

## Purpose
This platform driver registers regulator outputs for TI LM3631, LM3632, and LM36274 display/backlight PMIC variants. It covers boost regulators and positive/negative/reference LDOs, including optional external GPIO enable pins for some LDOs.

## Important APIs/Data Structures
The main table is `lm363x_regulator_desc[]`, indexed by platform-device ID values from the LMU MFD. It defines voltage ranges through `min_uV`, `uV_step`, `n_voltages`, selector registers, enable registers, and masks. `lm363x_regulator_enable_time()` decodes LM3631 enable-time registers. Helper functions fetch optional enable GPIOs and set external-enable bits.

## Control Flow
Probe gets the parent `struct ti_lmu`, selects the descriptor by `pdev->id`, optionally obtains an enable GPIO for VPOS/VNEG outputs, programs the external-enable mask when a GPIO is present, and registers the selected descriptor. Voltage operations are generic regmap helpers; enable time is custom for LM3631 LDOs.

## Dependencies
The file depends on LMU MFD register definitions, parent regmap, GPIO descriptor APIs, platform device IDs, and regulator core helpers.

## Integration Points
The LMU parent instantiates one platform device per regulator ID. Regulator core takes ownership of non-devm GPIO descriptors passed through `cfg.ena_gpiod`. Device tree provides `"enable"` GPIO arrays for external pin control.

## Risks
`pdev->id` must be a valid index into `lm363x_regulator_desc[]`; the driver does not bounds-check it. External enable programming must match the variant-specific register or GPIO control will not work. Boost descriptors lack enable operations and only expose voltage selection.

## Test/Build Signals
Build requires LMU headers and GPIO/regulator support. Runtime checks should register each expected child regulator, validate enable-time decoding for LM3631, verify optional GPIO ownership transfer, and confirm external-enable bits are programmed for LM3632/LM36274 VPOS/VNEG rails.
