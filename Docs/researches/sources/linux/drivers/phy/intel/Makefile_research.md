# Research: sources/linux/drivers/phy/intel/Makefile

## Purpose
This Makefile maps Intel PHY Kconfig symbols to the object files built by kbuild.

## Important APIs/Data Structures
Mappings are `PHY_INTEL_KEEMBAY_EMMC` to `phy-intel-keembay-emmc.o`, `PHY_INTEL_KEEMBAY_USB` to `phy-intel-keembay-usb.o`, `PHY_INTEL_LGM_COMBO` to `phy-intel-lgm-combo.o`, and `PHY_INTEL_LGM_EMMC` to `phy-intel-lgm-emmc.o`.

## Control Flow
For each enabled symbol, kbuild includes the corresponding object in built-in or module outputs as allowed by the symbol type.

## Dependencies
The Makefile depends on the Intel directory Kconfig symbols and source file names. It does not express subsystem dependencies directly.

## Integration Points
It is included by the parent PHY build system and links Intel platform PHY configuration to compilation.

## Risks
Kconfig/module naming help text can drift from object names if not updated together. The ComboPHY bool means this Makefile entry only contributes to built-in builds.

## Test/Build Signals
Build signals are the presence of the four expected objects when their symbols are enabled, and successful module output for the tristate Keem Bay and LGM eMMC drivers.
