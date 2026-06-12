# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_hwseq.c

## Purpose
This file implements DCN 3.0.3 power-gating hooks as intentional no-ops because DCN303 removes the relevant power-gating registers.

## Important APIs/Data Structures
Exports are `dcn303_dpp_pg_control`, `dcn303_hubp_pg_control`, `dcn303_dsc_pg_control`, and `dcn303_enable_power_gating_plane`. Each accepts the usual HWSEQ power-gating parameters but casts them to void and performs no register operations.

## Control Flow
Each function returns immediately after marking parameters unused. Comments document that DCN303 removes PG registers.

## Dependencies
The file includes `dcn303_hwseq.h`, DCE HWSEQ, register helpers, and `dc.h`, though the no-op implementations do not use register access.

## Integration Points
`dcn303_init.c` installs these no-ops after constructing the DCN30 base table, preventing inherited DCN30 power-gating code from touching absent registers.

## Risks
The main risk is accidental replacement with register-writing hooks on DCN303 hardware. Because functions do nothing, expected power savings from PG control are unavailable through these hooks.

## Test/Build Signals
Build verifies symbols exist. Runtime signals include DCN303 boot without power-gating register faults and no attempts to wait on absent PGFSM status.
