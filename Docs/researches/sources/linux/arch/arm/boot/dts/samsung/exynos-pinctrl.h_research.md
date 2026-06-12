# Research: sources/linux/arch/arm/boot/dts/samsung/exynos-pinctrl.h

## Purpose
This header defines common Exynos DTS pinctrl constants for pull configuration, power-down behavior, drive strength, and function selection. It standardizes device tree values across multiple Exynos generations.

## Important APIs/Data Structures
The file exports macro families such as `EXYNOS_PIN_PULL_*`, `EXYNOS_PIN_PDN_*`, `EXYNOS4_PIN_DRV_*`, `EXYNOS5260_PIN_DRV_*`, `EXYNOS5420_PIN_DRV_*`, and `EXYNOS_PIN_FUNC_*`. These form the vocabulary used in Samsung pinctrl nodes.

## Control Flow
There is no runtime code. DTS sources include the header, embed these constants in pin configuration properties, and the Exynos pinctrl driver interprets them during initialization and suspend/resume setup.

## Dependencies
It depends on Samsung/Exynos DT binding conventions and on the driver understanding the generation-specific drive-strength encodings. The comments make clear that some values apply only to subsets of Exynos SoCs.

## Integration Points
Exynos board and SoC DTS files include this header directly. It integrates with the Samsung pinctrl driver and with low-power configuration through the power-down mode constants.

## Risks
The shared header spans several Exynos generations, so applying the wrong drive-strength macro set to a given controller block is a realistic configuration hazard. Build tools cannot verify whether a valid numeric value is semantically correct for a specific bank.

## Test/Build Signals
Syntax and symbol use are validated indirectly by compiling DTS files that include the header. Suspend/resume and GPIO/peripheral behavior on real Exynos boards are the best functional signals.
