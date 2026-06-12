# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn302/dcn302_hwseq.h

## Purpose
This header declares DCN 3.0.2-specific power-gating control hooks.

## Important APIs/Data Structures
It declares `dcn302_dpp_pg_control`, `dcn302_hubp_pg_control`, and `dcn302_dsc_pg_control`, all taking `struct dce_hwseq *`, an instance index, and a `bool power_on`. It includes `hw_sequencer_private.h`.

## Control Flow
There is no executable flow. The functions are installed by `dcn302_init.c` into private HWSEQ hooks.

## Dependencies
The header depends on `dce_hwseq` and `bool` definitions from the private HW sequencer include chain.

## Integration Points
This is the compile-time contract between `dcn302_hwseq.c` and `dcn302_init.c`.

## Risks
Prototype changes would break table assignment or call sites. The small API surface makes behavior easy to audit but highly tied to register mappings in the implementation.

## Test/Build Signals
Compiler errors catch signature drift. Runtime coverage is through DCN302 power-gating transitions.
