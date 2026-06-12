# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn302/dcn302_init.c

## Purpose
This file constructs DCN 3.0.2 HWSS behavior by reusing the full DCN30 constructor and then overriding power-gating hooks with DCN302-specific implementations.

## Important APIs/Data Structures
The exported constructor is `dcn302_hw_sequencer_construct(struct dc *dc)`. It updates `dc->hwseq->funcs.dpp_pg_control`, `hubp_pg_control`, and `dsc_pg_control` after calling `dcn30_hw_sequencer_construct`.

## Control Flow
Construction is layered: call DCN30 base constructor, then replace three private function pointers. No public `dc->hwss` entries are otherwise changed.

## Dependencies
It includes `dcn302/dcn302_hwseq.h`, `dcn30/dcn30_init.h`, `dc.h`, and `dcn302_init.h`.

## Integration Points
DCN302 ASIC setup uses this constructor to inherit DCN30 sequencing while supplying correct DCN302 register-domain power-gating behavior.

## Risks
The constructor assumes DCN30 base initialization populates `dc->hwseq` before overrides. If additional DCN302 differences exist but are not overridden here, they will use DCN30 behavior.

## Test/Build Signals
Build verifies the override functions exist. Runtime signals include DCN302 boot plus DPP/HUBP/DSC power-gating transitions using DCN302 hooks.
