# Research: sources/linux/drivers/media/platform/rockchip/rkcif/rkcif-regs.h

## Purpose
This header defines CIF register constants, bit fields, helper macros, GRF register fields, and logical register indices for DVP and MIPI hardware blocks.

## Important APIs/data structures
Important macros include `RKCIF_REGISTER_NOTSUPPORTED`, `RKCIF_FETCH_Y()`, `RKCIF_XY_COORD()`, DVP control/interrupt/format/scaler bits, frame status bits, RK3568 GRF offsets and write-enable helper, and MIPI/DVP frame-end interrupt bits as used by the capture files. Logical enums `rkcif_dvp_register_index`, `rkcif_mipi_register_index`, and `rkcif_mipi_id_register_index` index SoC-specific register offset tables in match data.

## Control flow
No runtime flow is implemented here. The enums and macros drive control flow indirectly: capture modules translate logical register indices to SoC-specific offsets, skip unsupported registers using `RKCIF_REGISTER_NOTSUPPORTED`, program XY coordinate fields, and test/clear interrupt bits.

## Dependencies
This header relies on common kernel bit macros such as `BIT()` and `GENMASK()` being available through including source files. It is included by `rkcif-common.h` and directly by DVP/MIPI capture files.

## Integration points
DVP and MIPI match data tables in capture files must use these enum values exactly. Stream setup and IRQ handlers use the bit definitions to configure capture, clear interrupt state, and program format/scaler behavior.

## Risks
The logical index enums are ABI-like within the driver; reordering any enum value without updating all match data tables would cause writes to wrong registers. `RKCIF_REGISTER_NOTSUPPORTED` must not collide with a real offset. Format bit combinations are shared across SoC variants but not every variant supports every register.

## Test/build signals
Build-time signal is successful initialization of all register tables. Runtime signal comes from correct frame-end IRQs, proper buffer address writes, crop/scaler behavior, and no warnings from index bounds checks.
