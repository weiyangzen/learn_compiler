# Research: sources/linux/drivers/amba/tegra-ahb.c

## Purpose
This file provides a Tegra-specific platform driver that programs AHB arbitration and prefetch settings. It tunes bus behavior for USB and DMA masters, preserves/restores register context across suspend, and exposes an optional hook to mark SMMU initialization complete.

## Important APIs/Data Structures
- `struct tegra_ahb` stores the mapped register base, `struct device *`, and a flexible array holding saved register context.
- `tegra_ahb_gizmo[]` lists the register offsets that should be saved and restored.
- `tegra_ahb_gizmo_init()` programs arbitration priority, immediate service bits, and memory prefetch settings.
- `tegra_ahb_probe()` allocates state, corrects a legacy DT base-address quirk, maps registers, and initializes the hardware.
- `tegra_ahb_enable_smmu()` is exported when `CONFIG_TEGRA_IOMMU_SMMU` is enabled.

## Control Flow
The driver binds through `module_platform_driver(tegra_ahb_driver)` using OF compatibles `nvidia,tegra30-ahb` and `nvidia,tegra20-ahb`. Probe allocates one `tegra_ahb` object sized for all saved registers, fetches the MMIO resource, optionally subtracts `0x4` from a legacy misdescribed base address, maps the resource, stores driver data, and then writes the preferred arbitration/prefetch policy in `tegra_ahb_gizmo_init()`.

Suspend and resume iterate `tegra_ahb_gizmo[]` to snapshot and restore the selected registers. `tegra_ahb_enable_smmu()` finds the bound AHB device by OF node and sets `AHB_ARBITRATION_XBAR_CTRL_SMMU_INIT_DONE`.

## Dependencies
- Platform driver core and OF matching.
- MMIO helpers.
- Optional Tegra SMMU integration through exported `tegra_ahb_enable_smmu()`.

## Integration Points
- Tegra SoC boot and suspend/resume paths depend on the programmed AHB arbitration state.
- The SMMU code can call `tegra_ahb_enable_smmu()` once initialization is complete.
- Device tree provides both discovery and the legacy-base-address quirk input.

## Risks
- Register programming is SoC-specific and low-level; incorrect values can affect arbitration fairness or throughput.
- The DT base-address workaround mutates the resource start in place, which is pragmatic but assumes the specific low-byte error pattern.
- Suspend context coverage is limited to the offsets listed in `tegra_ahb_gizmo[]`.

## Test/Build Signals
- Built only when `CONFIG_TEGRA_AHB` is enabled.
- Runtime validation comes from successful probe on Tegra DT systems, preserved bus behavior across suspend/resume, and successful SMMU handoff where that feature is enabled.
