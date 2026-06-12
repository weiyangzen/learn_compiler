# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn201/dcn201_hwseq.h

## Purpose
This header declares the DCN 2.0.1 HWSS routines implemented by `dcn201_hwseq.c` for use by the generation init table and related HW sequencer code.

## Important APIs/Data Structures
The declarations cover hardware init, plane address programming, MPCC update/disconnect, pipe locking, cursor attributes, dmdata attributes, stream unblanking, and initialization blanking. It includes `hw_sequencer_private.h`, which supplies the core HWSS types such as `dc`, `dc_state`, `pipe_ctx`, `timing_generator`, and link settings.

## Control Flow
There is no executable flow. The header provides prototypes so `dcn201_init.c` can install these functions in `hw_sequencer_funcs` and `hwseq_private_funcs`.

## Dependencies
It depends on private HW sequencer definitions and on the caller including the larger display core type graph transitively. It does not define register mappings or function tables.

## Integration Points
The main integration point is `dcn201_init.c`, where these functions override selected DCN10/DCN20 defaults. Other DCN201-specific code can include this header without including the implementation file.

## Risks
Signature drift would break table assignment builds. Because several routines are installed into indirect function tables, wrong prototypes would also risk ABI-like mismatches inside the driver.

## Test/Build Signals
Compiler errors are the primary signal for header issues. Runtime signal comes from successful use of the corresponding function-table entries on DCN201 hardware.
