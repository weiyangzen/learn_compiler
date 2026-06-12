# Research: sources/linux/drivers/gpu/drm/amd/display/dc/inc/hw/pg_cntl.h

## Purpose
Declares display hardware power-gating control for pipe resources and global resources.

## Important APIs/Data Structures
`struct pg_cntl` stores `dc_context`, callback table, per-pipe resource enable matrix `pg_pipe_res_enable[PG_HW_PIPE_RESOURCES_NUM_ELEMENT][MAX_PIPES]`, and global resource enable array `pg_res_enable[PG_HW_RESOURCES_NUM_ELEMENT]`. `pg_cntl_funcs` exposes power controls for DSC, HUBP/DPP, HPO, IO clock, plane/OTG, MPCC, OPP, OPTC, DWB, memory, DIO, plus status init and debug printing.

## Control Flow
Power management code calls resource-specific callbacks with instance IDs and desired on/off state, then updates or prints status through implementation-specific callbacks.

## Dependencies
Includes `dc.h`, `dc_types.h`, and `hw_shared.h`; relies on resource enum counts from DC types and `MAX_PIPES`.

## Integration Points
Integrates with resource and hardware sequencing layers that gate display blocks around mode sets, idle periods, or ASIC power transitions.

## Risks
Incorrect enable bookkeeping can power off an active pipe block or keep unused hardware awake. Per-instance callbacks must validate indices against hardware limits.

## Test/Build Signals
Signals include display resume/modeset stability, power-gating debug logs, and absence of faults when enabling/disabling DSC, DPP, OPP, OPTC, and DWB resources.
