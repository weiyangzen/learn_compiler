# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn351/dcn351_init.h

## Purpose

This header declares the DCN351 hardware sequencer construction function.

## Important APIs and Data Structures

- `struct dc` is forward-declared.
- `dcn351_hw_sequencer_construct(struct dc *dc)` is the sole exported entry point for installing DCN351 callback tables.

## Control Flow

The header has no executable control flow. It lets construction code call into `dcn351_init.c`, where the public and private DCN351 hardware sequencer tables are copied onto the `struct dc` instance.

## Dependencies

The visible dependency is only `struct dc`; implementation details are hidden in `dcn351_init.c`.

## Integration Points

- Included by DCN351 construction code and by `dcn351_init.c`.
- The constructor mutates `dc->hwss` and `dc->hwseq->funcs`, so callers must ensure the `dc` object and its `hwseq` member are initialized.

## Risks

- The header does not encode preconditions; invalid or partially initialized `dc` input would fail in the implementation.
- Signature changes require updates in all DCN351 construction callers.

## Test and Build Signals

- Compile-time symbol resolution validates this declaration against the implementation.
- Runtime signal is successful DCN351 construction with populated hardware sequencer callbacks before display operations begin.
