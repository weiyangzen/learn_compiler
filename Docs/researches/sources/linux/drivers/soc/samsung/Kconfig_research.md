# Research: sources/linux/drivers/soc/samsung/Kconfig

## Purpose
Defines Samsung SoC support configuration, including Exynos ChipID/ASV, USI, PMU, regulator coupling, and legacy suspend-memory CRC options.

## Important APIs/Data Structures
- `menuconfig SOC_SAMSUNG` gates the menu.
- `EXYNOS_CHIPID` selects MFD syscon and SOC bus and can select ARM ASV extensions.
- `EXYNOS_USI` enables Universal Serial Interface configuration.
- `EXYNOS_PMU` selects MFD core and MMIO regmap, with optional ARMv7 PMU data.
- `EXYNOS_REGULATOR_COUPLER` enables Exynos-specific regulator balancing.

## Control Flow
Kconfig declaratively selects and constrains build symbols; no runtime control flow exists.

## Dependencies
Depends on `ARCH_EXYNOS`, `COMPILE_TEST`, ARM/ARM64, PM support for suspend CRC, and subsystem selections for syscon, SOC bus, MFD, and regmap.

## Integration Points
These symbols drive the Samsung Makefile objects and determine which platform drivers or initcall helpers are present in a kernel build.

## Risks
ARMv7-only extensions are deliberately separated; enabling them on ARM64 would add unused or invalid data. The top-level menu has no default, so platform defconfigs must select the needed features.

## Test/Build Signals
Validate through Exynos defconfigs, ARM and ARM64 builds, and COMPILE_TEST. Expected signals are correct object selection and no dependency warnings.
