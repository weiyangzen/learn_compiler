# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn35/dcn35_init.h

## Purpose

This header declares the DCN35 hardware sequencer construction function.

## Important APIs and Data Structures

- `struct dc` is forward-declared.
- `dcn35_hw_sequencer_construct(struct dc *dc)` is the sole exported construction entry point for installing DCN35 callback tables.

## Control Flow

The header itself has no runtime flow. It permits resource construction code to call into `dcn35_init.c`, where the public and private callback tables are assigned.

## Dependencies

The visible dependency is limited to `struct dc`. The implementation carries the full dependency set on DCE/DCN hardware sequencer headers.

## Integration Points

- Included by DCN35 construction code and by `dcn35_init.c`.
- The declared function expects `dc` and `dc->hwseq` to be valid before callback assignment.

## Risks

- Minimal headers do not express initialization preconditions; misuse with an incomplete `struct dc` can fail at runtime.
- Signature changes must be synchronized with all DCN35 resource construction callers.

## Test and Build Signals

- Compile-time symbol resolution validates that the constructor is defined and visible.
- Runtime signal is successful DCN35 device construction with populated `dc->hwss` and `dc->hwseq->funcs`.
