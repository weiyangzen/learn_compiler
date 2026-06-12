# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn303/dcn303_hwseq.h

## Purpose
This header declares DCN 3.0.3 no-op power-gating hooks.

## Important APIs/Data Structures
It declares DPP, HUBP, DSC, and plane power-gating functions taking `struct dce_hwseq *`, instance indices where applicable, and `bool` controls. It includes `hw_sequencer_private.h`.

## Control Flow
No executable flow exists. The declared functions are installed by `dcn303_init.c`.

## Dependencies
The header relies on private HW sequencer definitions for `dce_hwseq` and common types.

## Integration Points
It is the contract between `dcn303_hwseq.c` and the constructor that overrides inherited DCN30 power-gating hooks.

## Risks
The functions are intentionally no-op; callers must not depend on side effects beyond safely accepting the call.

## Test/Build Signals
Build validates declarations and definitions. Runtime signal is safe operation on DCN303 where PG registers are absent.
