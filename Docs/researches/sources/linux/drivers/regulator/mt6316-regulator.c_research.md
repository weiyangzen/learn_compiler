# Research: sources/linux/drivers/regulator/mt6316-regulator.c

## Purpose
This file implements an SPMI regulator driver for MediaTek MT6316 buck PMIC variants. It supports 2-phase, 3-phase, and 4-phase compatible strings with different buck descriptor arrays and set/clear enable semantics.

## Important APIs/Data Structures
`enum mt6316_type` selects 2-phase, 3-phase, or 4-phase variants. `struct mt6316_regulator_info` stores a descriptor plus debug and mode metadata. `MT6316_BUCK` builds descriptors with linear voltage ranges, set/clear enable registers, voltage selector registers, and mode/status fields. Variant arrays `mt6316bv_regulators[]`, `mt6316chk_regulators[]`, and `mt6316dt_regulators[]` list the rails for each compatible. `mt6316_vreg_setclr_ops` contains custom enable, disable, voltage, mode, and status callbacks.

## Control Flow
`mt6316_regulator_probe()` initializes an extended SPMI regmap, performs an initial wake-up read that may fail, reads chip ID again, selects the descriptor array from OF match data, then registers each regulator with driver data pointing at its info entry. Runtime enable/disable callbacks write set/clear registers. Voltage callbacks write or read selector fields. Mode callbacks map regulator framework modes to MT6316 hardware mode fields and poll/update mode registers. Status reads debug QI bits.

## Dependencies
The file depends on SPMI, regmap, regulator core, OF matching, and module support. It uses generic bit macros and regulator helpers but keeps MT6316 register definitions locally in this file.

## Integration Points
OF compatibles are `mediatek,mt6316b-regulator`, `mediatek,mt6316c-regulator`, and `mediatek,mt6316d-regulator`. The SPMI device provides bus access and match data chooses the rail set. Regulator consumers bind to descriptor names such as `vbuck1`, `vbuck2`, and variant-specific multi-phase buck rails.

## Risks
The first chip-ID read is intentionally ignored to wake the PMIC; removing this behavior can break probe on sleepy devices. Variant selection controls how many descriptors are registered, so incorrect compatible strings can expose wrong rails. Set/clear register offsets and mode fields are hardware-specific and not protected by generic helpers. Mode changes may need timing-sensitive verification.

## Test/Build Signals
Build should cover SPMI, OF, regmap, and regulator support. Probe tests should include all three compatibles, chip-ID second-read failures, and registration failures. Runtime tests should verify set/clear enable writes, voltage selector read/write, mode mapping, status reporting from debug registers, and wake-up read behavior.
