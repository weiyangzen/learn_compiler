# Research: sources/linux/sound/pci/ctxfi/ctresource.h

## Purpose
This header defines the generic resource abstraction shared by ctxfi resource managers.

## Important APIs and Data Structures
`enum RSCTYP` identifies SRC, SRCIMP, AMIXER, SUM, DAIO, and the sentinel. `struct rsc` stores index, type, conjugate index, master sample rate, hardware control block, hardware pointer, and operations. `struct rsc_ops` exposes master, next-conjugate, index, and output-slot methods. `struct rsc_mgr` stores bitmap state, availability, hardware control block, and hardware pointer.

## Control Flow
There is no executable control flow in the header. The declared functions initialize resources, release resources, initialize managers, and allocate/free bitmap ranges.

## Dependencies
It depends on Linux integer types and a forward-declared `struct hw` supplied by ctxfi hardware code.

## Integration Points
`ctresource.c` implements the API. `ctsrc.c`, mixer-related managers, and DAIO code embed or call these types to allocate chip resources.

## Risks
The bitfield widths in `struct rsc` limit index/conjugate/type/MSR storage and assume resource counts fit. Callers must match `RSCTYP` to the correct hardware manager callbacks.

## Test and Build Signals
Build success validates the shared type contract. Runtime stream/mixer setup validates that resources can be allocated, programmed, and released repeatedly.
