# Research: sources/linux/arch/arm64/boot/dts/exynos/exynos-pinctrl.h

## Purpose
This is the shared pinctrl constant header for Samsung Exynos DTS files. It standardizes symbolic values for pull settings, power-down behavior, drive-strength encoding, and mux function selection across several Exynos generations.

## Important APIs/Data Structures
Important macro families include `EXYNOS_PIN_PULL_*`, `EXYNOS_PIN_PDN_*`, several drive-strength groups (`EXYNOS5420_PIN_DRV_*`, `EXYNOS5433_PIN_DRV_*`, `EXYNOS7_*`, `EXYNOS850_HSI_*`), and `EXYNOS_PIN_FUNC_*`. The data structure is layered rather than flat: some values are shared broadly, while drive-strength families are intentionally SoC- or block-specific.

## Control Flow
The header is resolved during DTS preprocessing. Individual board or SoC includes pick the constant family that matches their controller block, and the resulting integers are written into DTBs for consumption by the Samsung pinctrl drivers.

## Dependencies
It depends on the Exynos pinctrl binding and on maintainers choosing the correct drive-strength family for the exact SoC block in use. The in-file comments are part of the dependency story because they explain where each numeric family applies.

## Integration Points
This header is reused across many Exynos board files and SoC includes, making it a shared ABI layer for pin control configuration throughout the Samsung arm64 DTS tree. It also coexists with more specific headers like the GS101 and ARTPEC variants, so authors must know which family applies in each subtree.

## Risks
The biggest risk is false similarity. Many macros have the same conceptual meaning across SoCs, but the allowed numeric encodings are not universal. Accidentally mixing a drive-strength family from one controller generation into another can create DTBs that compile but configure pins incorrectly at runtime.

## Test/Build Signals
Compile-time success means macros and includes are wired correctly, while stronger signals come from functioning GPIO, sleep-state, and alternate-function behavior on Exynos boards and from pinctrl state dumps aligning with the intended constants.
