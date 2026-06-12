# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/ibuf_ctrl_local.h

## Purpose
Defines local IBUF controller state snapshots for ISP2401 diagnostics.

## Important APIs/Data Structures
Defines `ibuf_ctrl_proc_state_t` with DMA, IBUF, destination, stream2mmio, counters, and FSM fields; defines `ibuf_ctrl_state_t` with recalculation/arbitration state and per-process states.

## Control Flow
No executable flow. The structures are filled by code that reads IBUF controller registers.

## Dependencies
Includes `ibuf_ctrl_global.h` and self-includes via guard, which is redundant but harmless.

## Integration Points
Used by host-side IBUF debug/configuration paths and tied to `N_STREAM2MMIO_SID_ID` process dimensions.

## Risks
State layout must match the hardware register block. The self-include is unusual and should remain guarded to avoid recursion.

## Test/Build Signals
Build validates `hrt_data` and dimension symbols. Runtime signal is meaningful IBUF state dumps during stream debugging.
