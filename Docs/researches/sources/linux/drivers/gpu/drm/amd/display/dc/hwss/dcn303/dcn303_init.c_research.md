# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_init.c

## Purpose
This file constructs DCN 3.0.3 HWSS behavior by using the DCN30 base constructor and replacing power-gating hooks with DCN303-safe no-ops.

## Important APIs/Data Structures
The constructor is `dcn303_hw_sequencer_construct(struct dc *dc)`. It overrides `dpp_pg_control`, `hubp_pg_control`, `dsc_pg_control`, and `enable_power_gating_plane`.

## Control Flow
The constructor calls `dcn30_hw_sequencer_construct(dc)` first, then updates four private function pointers in `dc->hwseq->funcs`.

## Dependencies
It includes `dcn303/dcn303_hwseq.h`, `dcn30/dcn30_init.h`, `dc.h`, and `dcn303_init.h`.

## Integration Points
DCN303 ASIC setup uses this constructor so generic power-gating callers can still call function pointers without touching removed PG registers.

## Risks
The constructor assumes all other DCN30 behavior is valid for DCN303. Missing an override could lead to register access to removed PG blocks.

## Test/Build Signals
Build catches missing symbols. Runtime signals include DCN303 boot and suspend/resume without power-gating register access failures.
