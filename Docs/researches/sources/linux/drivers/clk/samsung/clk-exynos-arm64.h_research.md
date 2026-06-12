# Research: sources/linux/drivers/clk/samsung/clk-exynos-arm64.h

## Purpose

This header exposes the shared arm64 Exynos CMU helper interface implemented in `clk-exynos-arm64.c`. It is the thin public surface that SoC-specific Samsung clock drivers include when they want to register a CMU domain using the common init and PM logic.

## Important APIs and Data Structures

- `exynos_arm64_register_cmu(struct device *dev, struct device_node *np, const struct samsung_cmu_info *cmu)`: non-PM shared registration path.
- `exynos_arm64_register_cmu_pm(struct platform_device *pdev, bool set_manual)`: PM-aware registration path used from probe functions.
- `exynos_arm64_cmu_suspend(struct device *dev)` and `exynos_arm64_cmu_resume(struct device *dev)`: suspend/resume helpers for drivers delegating PM state management to the shared implementation.
- Includes `clk.h`, so callers also gain access to the Samsung clock descriptor types such as `struct samsung_cmu_info`.

## Control Flow

This header does not implement flow itself, but it defines the points where SoC files hand control to the common backend. A typical integration pattern is:

1. Build one or more `struct samsung_cmu_info` tables in a SoC-specific source file.
2. In a probe or init callback, call `exynos_arm64_register_cmu()` or `exynos_arm64_register_cmu_pm()`.
3. Optionally wire suspend/resume callbacks through `exynos_arm64_cmu_suspend()` and `exynos_arm64_cmu_resume()`.

## Dependencies

- Depends on `clk.h` for Samsung clock framework types.
- Consumed by SoC-specific source files such as ARTPEC/Exynos CMU drivers.
- The signatures assume Linux device-model types (`struct device`, `struct device_node`, `struct platform_device`) are visible from the including translation unit's headers.

## Integration Points

- This is the explicit contract between per-SoC CMU description files and the shared arm64 CMU helper implementation.
- The meaning of the `bool` parameter in `exynos_arm64_register_cmu_pm()` must stay aligned with the implementation; the header names it `set_manual`, while the implementation parameter is named `init_clk_regs`, but both refer to whether initialization writes should be performed.
- Any new shared CMU behavior intended for broad reuse would typically surface through this header.

## Risks

- Because the interface is small, API drift is the main risk. Signature changes require synchronized updates in all SoC-specific callers.
- The name difference between the header's `set_manual` parameter and the implementation's local name `init_clk_regs` can create mild ambiguity for readers, even though the type and behavior match.

## Test/Build Signals

- Compile-time inclusion by dependent CMU drivers is the main validation mechanism.
- Mismatches between declarations here and definitions in `clk-exynos-arm64.c` would surface immediately as build failures.
