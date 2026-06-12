# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dcn32/dcn32_init.h

## Purpose

This header exposes the single DCN32 hardware sequencer construction entry point to the rest of the AMD Display Core driver.

## Important APIs and Data Structures

- `struct dc` is forward-declared.
- `dcn32_hw_sequencer_init_functions(struct dc *dc)` is declared as the function that installs DCN32 public and private hardware sequencer callback tables.

## Control Flow

The header has no executable flow. It enables resource construction code to call the DCN32 init function without including the implementation file.

## Dependencies

The only visible dependency is `struct dc`; implementation dependencies are isolated in `dcn32_init.c`.

## Integration Points

- Included by DCN32 construction code and by `dcn32_init.c`.
- The declared function writes into `dc->hwss` and `dc->hwseq->funcs`, so callers must pass a fully allocated `struct dc` with `dc->hwseq` available.

## Risks

- The minimal declaration hides preconditions; callers must know that `dc` and `dc->hwseq` must be valid.
- Changing the function name or signature requires coordinated changes in resource construction code.

## Test and Build Signals

- Compile-time symbol resolution validates the header contract.
- Runtime signal is that DCN32 device construction has populated hardware sequencer callbacks before any display commit path executes.
