# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/ibuf_ctrl_global.h

## Purpose
Defines global IBUF controller configuration structures and constants for ISP2401.

## Important APIs/Data Structures
Defines main-controller FSM masks, DMA sync values, `isp2401_ib_buffer_t`, and `ibuf_ctrl_cfg_t` containing DMA config, input buffer geometry, destination buffer config, store counts, and Stream2MMIO commands. Declares `N_IBUF_CTRL_PROCS`.

## Control Flow
No executable flow. The configuration object is consumed by code that programs IBUF, DMA, and Stream2MMIO blocks.

## Dependencies
Depends on `type_support.h` and `ibuf_cntrl_defs.h`.

## Integration Points
Connects IBUF controller setup to input DMA and Stream2MMIO command programming.

## Risks
Config fields are low-level hardware values, not abstract units. Bad stride/address/count settings can corrupt frame input or hang synchronization.

## Test/Build Signals
Build validates register constants. Runtime validation is correct input-buffer allocation, DMA movement, and frame store counts.
