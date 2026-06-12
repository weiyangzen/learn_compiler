# Research: sources/linux/drivers/phy/samsung/phy-exynos-mipi-video.c

## Purpose
This file implements the Samsung S5P/Exynos MIPI CSI-2/DSI DPHY provider. It exposes multiple MIPI PHY instances and coordinates shared enable/reset bits for coupled CSI and DSI PHYs.

## Important APIs and Data Structures
`enum exynos_mipi_phy_id` identifies CSIS and DSIM PHY slots. `struct mipi_phy_device_desc` describes the number of PHYs, required regmaps, and per-PHY register fields. `struct exynos_mipi_video_phy` stores regmaps, generic PHY handles, per-PHY descriptors, and a spinlock. The PHY API consists of power-on and power-off callbacks plus a custom xlate function.

## Control Flow
Probe selects the SoC descriptor, resolves the parent syscon or named syscon phandles, creates one generic PHY per descriptor entry, and registers `exynos_mipi_video_phy_xlate()`. Power changes call `__set_phy_state()`, which serializes register updates, manages reset bits, and keeps the shared enable bit asserted while a coupled PHY remains powered.

## Dependencies
The driver depends on OF, generic PHY, regmap/syscon, spinlocks, and Exynos PMU register definitions. Exynos5433 and Exynos7870 variants additionally depend on display and camera sysreg phandles named by the descriptor.

## Integration Points
Compatibles cover S5PV210, Exynos5420, Exynos5433, and Exynos7870. CSI and DSI controller nodes select a PHY by phandle argument index. The driver integrates with PMU, display sysreg, and camera sysreg blocks depending on SoC.

## Risks
Coupled PHY handling depends on `phy->power_count`, so incorrect generic PHY lifecycle usage can disable shared PMU bits too early. Descriptor register-map indices and reset bits must match the SoC. `WARN_ON(args->args[0] >= state->num_phys)` protects invalid indices but still indicates a device-tree error.

## Test and Build Signals
Build signal is `CONFIG_PHY_EXYNOS_MIPI_VIDEO`. Runtime signals include successful syscon lookup for every descriptor regmap, correct creation of all PHY indices, camera/display PHY power sequencing, and no shared-isolation regressions when CSI and DSI users overlap.
