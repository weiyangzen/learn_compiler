# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_stream2mmio_local.h

## Purpose
Defines local Stream2MMIO state structures for ISP2401 diagnostics.

## Important APIs/Data Structures
Defines `stream2mmio_sid_state_t` containing received/pixel/store counters, FSM state, and command state; defines `stream2mmio_state_t` with a per-SID state array.

## Control Flow
No executable flow. Structures are populated by private state-read helpers.

## Dependencies
Depends on `isys_stream2mmio_global.h`.

## Integration Points
Used by `isys_stream2mmio_private.h` to report Stream2MMIO state.

## Risks
The per-SID array uses `N_STREAM2MMIO_SID_ID`; topology-specific limits must be applied by readers to avoid interpreting unused entries.

## Test/Build Signals
Build validates SID constants and `hrt_data`. Runtime signal is coherent Stream2MMIO debug state.
