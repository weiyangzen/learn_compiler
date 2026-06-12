# Research: sources/linux/drivers/phy/lantiq/Kconfig

## Purpose
This Kconfig file declares Lantiq/Intel XWAY family PHY options for VRX200/ARX300 PCIe and RCU-based USB2 PHY support.

## Important APIs/Data Structures
The symbols are `PHY_LANTIQ_VRX200_PCIE` and `PHY_LANTIQ_RCU_USB2`. The PCIe option selects `GENERIC_PHY` and `REGMAP_MMIO`; the USB2 option selects `GENERIC_PHY`.

## Control Flow
Kconfig exposes both tristate options when `SOC_TYPE_XWAY` or `COMPILE_TEST` constraints are satisfied. Enabled symbols are translated into object files by the Lantiq Makefile.

## Dependencies
Both options depend on OF. PCIe additionally requires `HAS_IOMEM`; USB2 depends on `OF && (SOC_TYPE_XWAY || COMPILE_TEST)`.

## Integration Points
The symbols are consumed by `drivers/phy/lantiq/Makefile` and determine whether XWAY PCIe and USB controller drivers can bind to their PHY providers.

## Risks
The options cover older SoC families with variant-specific register layouts, so source-level match data must remain accurate. Kconfig does not select reset or clock frameworks directly, implying the drivers either avoid them or rely on platform defaults.

## Test/Build Signals
Build verification should enable each symbol as built-in and module under XWAY and `COMPILE_TEST` configurations and confirm the expected objects compile.
