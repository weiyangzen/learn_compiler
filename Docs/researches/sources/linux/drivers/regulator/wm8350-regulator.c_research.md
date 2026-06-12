# Research: sources/linux/drivers/regulator/wm8350-regulator.c

## Purpose
This file implements voltage and current regulator support for the Wolfson WM8350 PMIC. It covers six DCDCs, four LDOs, two current sinks, exported PMIC helper APIs, and LED registration that combines current sinks with DCDC supplies.

## Important APIs and Data Structures
- `wm8350_reg[]` is the descriptor table for all WM8350 regulators, including DCDC, LDO, and ISINK entries.
- `wm8350_dcdc_ops`, `wm8350_dcdc2_5_ops`, `wm8350_ldo_ops`, and `wm8350_isink_ops` split operation support by hardware capability.
- `isink_cur[]` is the current-limit table for ISINK regulators.
- Exported helpers include `wm8350_isink_set_flash()`, `wm8350_dcdc_set_slot()`, `wm8350_ldo_set_slot()`, `wm8350_dcdc25_set_mode()`, `wm8350_register_regulator()`, and `wm8350_register_led()`.
- `pmic_uv_handler()` maps regulator IRQs to under-voltage or regulation-out notifier events.

## Control Flow
Regulator probe validates the platform ID, snapshots DCDC hibernate-mode bits for DCDC1/3/4/6, registers the descriptor with the parent regmap, and registers the associated WM8350 IRQ. Remove frees that IRQ.

DCDC1/3/4/6 support voltage selection, mode control, optimum-mode selection, and suspend state programming. DCDC2/5 are special boost/current-source related converters with suspend enable/disable only. LDOs support linear-range voltage selection and suspend voltage/enable control. ISINK enable sequences set current sink and drive bits, optionally requesting the configured DCDC supply.

LED registration creates regulator consumers for an ISINK and DCDC pair, stores the ISINK-to-DCDC relationship, and instantiates a `wm8350-led` platform device.

## Dependencies
- WM8350 MFD core, PMIC register definitions, IRQ registration, regmap, and PMIC state storage.
- Regulator framework regmap helpers and notifier chain.
- Platform init data for each regulator.
- LED platform data when using `wm8350_register_led()`.

## Integration Points
- Platform driver name and alias are `wm8350-regulator`.
- External WM8350 board or MFD code calls exported registration helpers to instantiate regulators and LEDs.
- Regulator IDs map directly into `wm8350_reg[]` and WM8350 PMIC register constants.
- IRQs report under-voltage for voltage rails and regulation-out for current sinks.

## Risks
- Several helper functions write registers directly and do not consistently check return values from read/write operations.
- `wm8350_regulator_probe()` does not call `platform_set_drvdata(pdev, rdev)`, while remove expects `platform_get_drvdata(pdev)` to return an `rdev`; this is a notable lifecycle risk.
- LED registration can leave the first registered regulator in place if registering the second regulator fails.
- DCDC2/5 have intentionally limited regulator operations; consumers expecting voltage control will not get it.

## Test and Build Signals
- Build requires WM8350 MFD, PMIC headers, platform device support, and regulator framework.
- Probe/remove tests should specifically cover IRQ registration and the driver-data lifecycle.
- Runtime tests should cover DCDC mode changes, suspend enable/disable, LDO suspend voltage, ISINK flash/current behavior, and LED registration failure paths.
- Fault tests should verify under-voltage and current-sink IRQs generate the expected regulator notifier events.
