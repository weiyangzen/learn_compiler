# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_wb.h

## Purpose
`dpu_hw_wb.h` declares the writeback hardware wrapper interface used by DPU writeback encoders and jobs.

## Important APIs/Data Structures
`struct dpu_hw_wb_cfg` carries destination framebuffer layout, interface mode, ROI, and crop rectangles. `struct dpu_hw_wb_ops` exposes callbacks for destination address, output format, ROI, QoS LUT, CDP, clock force, and pingpong binding. `struct dpu_hw_wb` stores the register map, writeback index, catalog capabilities, and ops. `dpu_hw_wb_init()` constructs a writeback wrapper.

## Control Flow
No executable flow exists in the header. The ops table is populated by `dpu_hw_wb.c` according to catalog feature bits and MDSS version.

## Dependencies
It includes DPU catalog, MDSS, top, util, and pingpong headers because writeback programming needs shared enums, layout structs, QoS helpers, and pingpong identifiers.

## Integration Points
KMS writeback initialization and DPU writeback job handling use this interface to program WB hardware. Encoder topology code can bind a writeback block to a pingpong block through the declared callback.

## Risks
Callers must null-check optional ops. ROI and crop both exist in the config struct, but the listed implementation only uses ROI for output sizing. Writeback capabilities must come from catalog data that matches the hardware generation.

## Test/Build Signals
Compile signals include writeback users resolving all declarations. Runtime signals include successful writeback job programming, correct destination layout, and safe no-op behavior where optional feature callbacks are absent.
