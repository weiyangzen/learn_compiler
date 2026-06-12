# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce112/dce112_hwseq.h

## Purpose

This header exposes the DCE 11.2 hardware sequencer constructor. It is intentionally narrow because DCE 11.2 reuses the DCE 11.0 sequencer API surface and only needs a generation-specific constructor for resource initialization.

## Important APIs and Data Structures

- `dce112_hw_sequencer_construct(struct dc *dc)` is the only exported API.
- The header includes `core_types.h` and `hw_sequencer_private.h`.
- It forward-declares `struct dc`, which is the object modified by the constructor.

## Control Flow

The header has no executable control flow. It enables resource code to call the constructor, which installs DCE 11.0 callbacks and overrides display power gating in the implementation file.

## Dependencies

- Depends on DC core type definitions and private sequencer definitions through its includes.
- The implementation depends on `dce110_hwseq.h`, but this header does not expose that inheritance directly.

## Integration Points

- Included by DCE 11.2 resource construction code when creating or initializing a `struct dc`.
- The constructor declared here becomes the generation-specific hook that selects DCE 11.2 behavior without exporting additional helpers.

## Risks

- Since only the constructor is exported, any other DCE 11.2-specific sequencing need would require adding a new declaration or routing through function tables.
- A prototype mismatch with the implementation or resource caller would fail at build time.

## Test and Build Signals

- Build validation comes from successful compilation and linking of DCE 11.2 resource code and `dce112_hwseq.c`.
- Runtime validation is indirect through DCE 11.2 display init and mode set paths using the installed function tables.
