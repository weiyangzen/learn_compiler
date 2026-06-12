# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/clk/seq.h

## Purpose
This header provides short clock-specific macros over the NVKM bus hardware sequencer API for NV50 clock programming scripts.

## Important APIs/Data Structures
Macros include `clk_init`, `clk_exec`, `clk_have`, `clk_rd32`, `clk_wr32`, `clk_mask`, `clk_setf`, `clk_wait`, and `clk_nsec`. They operate on a structure containing `struct hwsq base` and named register members.

## Control Flow
The macros do not execute independently; they are used by `nv50_clk_calc` to construct a sequencer program and by `nv50_clk_prog`/`tidy` to execute or discard it.

## Dependencies
The header includes `<subdev/bus/hwsq.h>` and depends on HWSQ register objects initialized in `nv50_clk_new_`.

## Integration Points
Currently used by the NV50 clock implementation. It keeps the generated clock script readable while still targeting generic HWSQ helpers.

## Risks
The token-pasting macros require exact register member names such as `r_fifo` and `r_mast`. Misnamed or uninitialized registers produce invalid scripts at runtime rather than clear compile-time errors in all cases.

## Test/Build Signals
Compile `nv50.c` and execute an NV50 reclock path to verify script generation, register writes, waits, and cleanup.
