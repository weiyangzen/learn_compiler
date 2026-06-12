# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/mcif_wb.h

## Purpose
Declares the MCIF writeback interface for configuring memory-client writeback buffers, arbitration, IRQ behavior, warmup, and frame dump conversion.

## Important APIs/Data Structures
`mmhubbub_wbif_mode` enumerates packed 4:4:4, FP16, and planar 4:2:0 writeback modes. `mcif_arb_params` contains watermark, slice, scaled-time, and DRAM speed-change timing values. `mcif_irq_params` enables software, slice, overrun, and VCE-related interrupts. `mcif_wb_frame_dump_info` records dump dimensions, pitches, size, and DWB scaler format. `mcif_wb_funcs` provides warmup, enable/disable, buffer, arbitration, IRQ, and frame dump callbacks.

## Control Flow
Writeback setup typically warms MCIF, configures destination buffers and arbitration, enables IRQs if needed, then enables MCIF. `dump_frame` is a readback/conversion hook using source and destination luma/chroma buffers.

## Dependencies
Includes `dc_hw_types.h` and references DWB scaler mode, warmup params, and buffer params declared in related display writeback types.

## Integration Points
Integrates with DWB hardware and MPC/OPTC writeback routing. It is part of the DC writeback pipeline where composed display output is written back to memory.

## Risks
Incorrect pitch, format, or destination height programming can corrupt frame dumps. Watermark and arbitration mistakes can cause overrun or underrun interrupts.

## Test/Build Signals
Compile coverage checks callback signatures. Runtime signals are writeback enablement, IRQ/overrun behavior, and validated dumped frame geometry/content.
