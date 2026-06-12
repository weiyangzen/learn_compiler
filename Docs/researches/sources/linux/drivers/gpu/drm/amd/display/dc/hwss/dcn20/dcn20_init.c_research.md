# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn20/dcn20_init.c

## Purpose
This file constructs the DCN 2.0 hardware sequencer dispatch tables. It does not implement sequencing logic directly; it selects DCE110, DCN10, and DCN20 routines and installs them into `dc->hwss` and `dc->hwseq->funcs`.

## Important APIs/Data Structures
The key API is `dcn20_hw_sequencer_construct(struct dc *dc)`. The public table is `static const struct hw_sequencer_funcs dcn20_funcs`; the private table is `static const struct hwseq_private_funcs dcn20_private_funcs`. These tables cover stream enable/blanking, bandwidth, plane programming, color, writeback, dmdata, VM/system context, power gating, ODM, DSC, and LUT hooks.

## Control Flow
Construction is a straight assignment: the caller passes a `dc`, the file copies `dcn20_funcs` into `dc->hwss`, then copies `dcn20_private_funcs` into `dc->hwseq->funcs`. Runtime control flow is therefore determined by later indirect calls through those tables.

## Dependencies
The table entries are declared through `dce110/dce110_hwseq.h`, `dcn10/dcn10_hwseq.h`, and `dcn20/dcn20_hwseq.h`. The local declaration comes from `dcn20_init.h`.

## Integration Points
This is the generation hook used by DC construction for DCN20 ASICs. Higher layers use the generic `dc->hwss` API, while private pipe sequencing uses `dc->hwseq->funcs`. Several later generations reuse or override selected DCN20 entries.

## Risks
The file relies on exact function-table compatibility. A missing entry can disable a feature path, while a mismatched inherited routine can produce subtle display, bandwidth, or power sequencing regressions. The constructor assumes `dc->hwseq` is already allocated.

## Test/Build Signals
Build coverage should catch missing prototypes or incompatible function pointer types. Functional signals are boot display initialization, stream enable/disable, plane updates, writeback, dmdata, clock/power gating, DSC, ODM, and color/LUT programming on DCN20 hardware.
