# Research: sources/linux/include/linux/soc/samsung/exynos-regs-pmu.h

## Purpose
Provides a Samsung Exynos PMU register catalog for central sequencing, wakeup masks/status, PHY control, inform/spare registers, core/common/L2 power blocks, pad retention, low-power clock/reset/memory registers, and newer GS101/Exynos Auto PMU areas.

## Important APIs/Data Structures
There are no functions or structs. The key data is symbolic register offsets and bit definitions such as central sequence configuration, standby WFI/WFE masks, software reset, wakeup-mask registers, MIPI/USB PHY control bits, core-local power fields, PS_HOLD fields, and large SoC-specific GS101/Exynos Auto register ranges.

## Control Flow
PMU users read or write these offsets through PMU regmap/MMIO mappings. Suspend/resume, reset, wakeup, PHY, and power-domain code sequence registers in their own state machines.

## Dependencies
Depends on Samsung Exynos PMU hardware layouts and common bit macros from consumers. The file intentionally lists used PMU SFRs, not every SoC register.

## Integration Points
Exynos PMU, power-management, PHY, pinctrl/wakeup, watchdog/reset, and SoC drivers include this file for shared register names.

## Risks
The register map spans many SoCs with subtle differences. Reusing an offset on the wrong SoC can program unrelated PMU state. Low-power and wakeup registers are especially sensitive.

## Test/Build Signals
Build signals are Samsung PMU clients compiling. Runtime signals include working suspend/resume wake sources, PHY power bits toggling expected hardware, software reset paths, and GS101-specific users accessing valid offsets.
