# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_stream2mmio_private.h

## Purpose
Implements private Stream2MMIO register access, state collection, and debug dumping for ISP2401.

## Important APIs/Data Structures
Provides register load/store helpers and state get/dump helpers using `stream2mmio_state_t` and per-SID register definitions.

## Control Flow
Helpers compute register addresses from Stream2MMIO base plus register index/stride. State routines iterate supported SIDs and read counters/FSM registers.

## Dependencies
Depends on `stream2mmio_defs.h`, `isys_stream2mmio.h`, `device_access.h`, `assert_support.h`, and `print_support.h`.

## Integration Points
Used by Stream2MMIO setup/diagnostics and by IBUF controller configuration that issues stream2mmio commands.

## Risks
Address arithmetic and SID limits must match hardware. As with other private headers, non-inline function bodies in headers require controlled inclusion.

## Test/Build Signals
Build validates register constants and base arrays. Runtime validation is correct stream packet storage and useful state dumps.
