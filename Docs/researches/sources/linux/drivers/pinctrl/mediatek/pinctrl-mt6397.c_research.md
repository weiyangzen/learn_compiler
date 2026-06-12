# Research: sources/linux/drivers/pinctrl/mediatek/pinctrl-mt6397.c

## Purpose
This file provides the MediaTek MT6397 PMIC pinctrl descriptor and platform driver. It adapts the legacy MediaTek pinctrl common core to registers accessed through the parent MT6397 MFD regmap instead of direct MMIO.

## Important APIs/Data Structures
- `MT6397_PIN_REG_BASE`: base register offset for the PMIC pinctrl block.
- `mt6397_pinctrl_data`: `struct mtk_pinctrl_devdata` with MT6397 pin table, register offsets, mux layout fields, and unsupported IES/SMT markers.
- `mt6397_pinctrl_probe()`: retrieves the parent `struct mt6397_chip` and calls `mtk_pctrl_init()` with the parent regmap.
- `mt6397_pctrl_match`: OF match table for `mediatek,mt6397-pinctrl`.

## Control Flow
The built-in platform driver probes when the MFD child device is created and matched. Probe reads parent driver data, extracts the PMIC regmap, and delegates all pinctrl registration and operation setup to `mtk_pctrl_init()` using `mt6397_pinctrl_data`.

## Dependencies
It depends on the MT6397 MFD core, OF platform matching, the legacy MediaTek pinctrl common core, MT6397 pin definitions from `pinctrl-mtk-mt6397.h`, and generic pinconf declarations.

## Integration Points
This driver is selected by `CONFIG_PINCTRL_MT6397` and typically instantiated as an MFD child of the MT6397 PMIC. The parent regmap is the bridge between pinctrl operations and PMIC register access. Firmware compatible `mediatek,mt6397-pinctrl` binds the platform device.

## Risks
The driver assumes parent driver data is a valid `struct mt6397_chip` with an initialized regmap. IES and SMT are marked unsupported, so consumers expecting those pinconf features must handle failure. Register offset and mux format fields are compact and PMIC-specific; wrong values can affect unrelated PMIC registers.

## Test/Build Signals
Build with `CONFIG_PINCTRL_MT6397` and MT6397 MFD support should compile this built-in driver. Runtime validation should verify child-device creation, successful probe through the parent regmap, pin mux changes, pull enable/select, GPIO direction/data, and graceful rejection of unsupported IES/SMT configuration.
