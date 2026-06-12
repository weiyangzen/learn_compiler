# Research: sources/linux/drivers/phy/intel/Kconfig

## Purpose
This Kconfig file declares Intel PHY driver options for Keem Bay eMMC, Keem Bay USB, Lightning Mountain ComboPHY, and Lightning Mountain eMMC.

## Important APIs/Data Structures
The key symbols are `PHY_INTEL_KEEMBAY_EMMC`, `PHY_INTEL_KEEMBAY_USB`, `PHY_INTEL_LGM_COMBO`, and `PHY_INTEL_LGM_EMMC`. Keem Bay options select `GENERIC_PHY` and `REGMAP_MMIO`; LGM Combo selects `MFD_SYSCON`, `GENERIC_PHY`, and `REGMAP`; LGM eMMC selects `GENERIC_PHY`.

## Control Flow
Kconfig exposes these options according to architecture and `COMPILE_TEST` constraints. Enabled symbols drive object inclusion in the Intel PHY Makefile.

## Dependencies
Keem Bay drivers depend on `ARCH_KEEMBAY || COMPILE_TEST` and `HAS_IOMEM`. LGM drivers depend on `X86 || COMPILE_TEST`; ComboPHY also requires `OF && HAS_IOMEM`.

## Integration Points
These symbols are consumed by `drivers/phy/intel/Makefile` and determine which platform PHY providers are available to Intel SoC controller drivers.

## Risks
`PHY_INTEL_LGM_COMBO` is a bool rather than tristate, unlike the other Intel options, so it cannot be built as a module. LGM eMMC does not select `MFD_SYSCON` despite using syscon lookup in the driver, relying on other configuration paths to supply it.

## Test/Build Signals
Build verification should cover built-in and module cases for tristate symbols, plus the bool ComboPHY path. `COMPILE_TEST` builds on non-target architectures should catch API drift.
