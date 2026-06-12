# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce80/dce80_hwseq.h

## Purpose

This header exposes the DCE 8.0 hardware sequencer constructor. The implementation uses that constructor to install a mostly DCE 11.0-derived callback table with selected DCE 8.0-compatible overrides.

## Important APIs and Data Structures

- `dce80_hw_sequencer_construct(struct dc *dc)` is the only exported API.
- The header includes `core_types.h` and `hw_sequencer_private.h`.
- It forward-declares `struct dc`.

## Control Flow

The header contains no executable control flow. It provides the declaration resource code uses to select the DCE 8.0 sequencer constructor.

## Dependencies

- Depends on DC core and private HWSS type headers.
- The implementation depends on DCE 11.0, DCE 10.0, shared DCE helpers, and DCE 8.0 register headers.

## Integration Points

- Included by DCE 8.0 resource construction code.
- The constructor declared here populates `dc->hwss` and `dc->hwseq->funcs`, which are used by common display commit and initialization paths.

## Risks

- Any signature mismatch between this declaration and the implementation breaks resource construction builds.
- Since there are no additional exported DCE 8.0 helpers, behavior customization must occur through constructor-installed callbacks.

## Test and Build Signals

- Build validation comes from successful compilation and linkage of DCE 8.0 resource code and `dce80_hwseq.c`.
- Runtime validation is DCE 8.0 display initialization and mode setting after the constructor has installed the callback table.
