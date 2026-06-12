# Research: sources/linux/drivers/video/fbdev/carminefb_regs.h

## Purpose
`carminefb_regs.h` is the hardware register definition header for the Carmine fbdev driver. It maps register block offsets, display-layer register offsets, bit masks, shifts, and initialization constants used to program display output and DRAM/controller state.

## Important APIs/Data Structures
The file defines major register-block bases such as `CARMINE_GRAPH_REG`, `CARMINE_DISP0_REG`, `CARMINE_DISP1_REG`, `CARMINE_WB_REG`, `CARMINE_DCTL_REG`, and `CARMINE_CTL_REG`. It provides bit masks for layer enable, display enable, direct RGBA mode, DRAM state polling, cursor priority, display timing shifts, window/layer register offsets, blend/transparency registers, clock/reset registers, and graph DC offsets.

## Control Flow
There is no executable control flow. `carminefb.c` combines these constants with mode timing values and DRAM defaults to emit `writel()` calls during hardware init and mode setting.

## Dependencies
The header is consumed by `carminefb.c` and assumes the rest of the driver will provide MMIO accessors and selected DRAM values from `carminefb.h`.

## Integration Points
`carmine_init_display_param()` uses the layer/window/blend/transparency offsets heavily. `set_display_parameters()` uses timing register offsets and shift constants. `init_hardware()` uses control, DCTL, writeback, graph interrupt mask, and DC offset constants.

## Risks
The constants are a direct hardware contract; a wrong offset or mask would silently program the wrong register. Some layer definitions use non-contiguous offsets for layers 6 and 7, so table-driven changes must preserve these exceptions. Width-unit and shift constants encode hardware packing rules that callers must satisfy.

## Test/Build Signals
Build validation is simple inclusion in `carminefb.c`. Runtime validation requires probing real or emulated Carmine hardware and verifying display timing, layer base addresses, clock/reset sequencing, and DRAM state transitions.
