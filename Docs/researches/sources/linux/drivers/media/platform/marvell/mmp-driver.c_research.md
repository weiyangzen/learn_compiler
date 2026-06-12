# Research: sources/linux/drivers/media/platform/marvell/mmp-driver.c

## Purpose
This file is the platform/OF glue for Marvell MMP and Armada 610 camera controllers. It initializes platform clocks, MMIO, DPHY data, runtime PM, IRQ routing, and async sensor matching, then delegates capture behavior to `mcam-core`.

## Important APIs/Data Structures
- `mcam_clks` names the core clocks: `axi`, `func`, and `phy`.
- `mmp_camera` wraps the platform device, shared `mcam_camera`, list node, MIPI clock, and IRQ number.
- `mmpcam_calc_dphy()` computes CSI2 DPHY register values from platform data and MIPI clock rate.
- `mmpcam_irq()` bridges platform IRQ status into `mccic_irq()`.
- `mmpcam_pm_ops` combines runtime PM clock gating with system suspend/resume callbacks.
- `mmpcam_driver` registers the `marvell,mmp2-ccic` OF-compatible platform driver.

## Control Flow
Probe allocates state, copies platform data or applies default clock values, handles optional MIPI clock/DPHY needs, selects `MCAM_ARMADA610` and DMA-SG mode, maps MMIO, gets clocks, registers the V4L2 device, creates an async match from the OF graph endpoint, calls `mccic_register()`, registers an OF clock provider for sensor `mclk`, requests the shared IRQ, and enables runtime PM.

Runtime resume enables the configured clocks in order, and runtime suspend disables them in reverse order. System suspend/resume delegate to `mccic_suspend()` and `mccic_resume()` when the device is not runtime-suspended.

## Dependencies
- Platform device, OF graph/platform, runtime PM, clk, MMIO, and interrupt APIs.
- MMP camera platform data definitions.
- Shared Marvell core through `mcam-core.h`.

## Integration Points
- The shared core consumes the populated `mcam_camera` fields for bus type, DPHY registers, lane count, clocks, and DMA-SG buffer mode.
- The OF graph endpoint links the controller to a sensor subdevice through V4L2 async binding.
- The registered clock provider exposes the core's sensor master clock to device-tree consumers.

## Risks
- The source assigns `mcam->chip_id = MCAM_ARMADA610` twice, which is harmless but signals low-level churn.
- If MIPI is selected and DPHY data is incomplete, missing `mipi` clock handling can abort probe.
- Platform data and device-tree paths are mixed; some defaults are hardcoded for OLPC XO 1.75 and may not suit other boards.
- DMA-SG mode relies on the shared core's stop/restart between frames.

## Test/Build Signals
- Build with `CONFIG_VIDEO_MMP_CAMERA`, including `COMPILE_TEST`.
- OF probe should find a graph endpoint, register a V4L2 device, call `mccic_register()`, add a clock provider, and request the IRQ.
- Runtime tests should cover parallel and CSI2 bus configurations, clock enable/disable order, suspend/resume while open, and streaming in DMA-SG mode.
