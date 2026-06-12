# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce60/dce60_hwseq.h

## Purpose

This header exposes the DCE 6.0 hardware sequencer constructor. The implementation uses it to install a DCE 11.0-derived sequencer with DCE 6.0-specific surface, lock, bandwidth, and power-gating overrides.

## Important APIs and Data Structures

- `dce60_hw_sequencer_construct(struct dc *dc)` is the only exported API.
- The header includes `core_types.h` and `hw_sequencer_private.h`.
- It forward-declares `struct dc`, which is modified by the constructor.

## Control Flow

There is no executable control flow in the header. Resource construction calls the declared constructor, and the implementation handles function table installation.

## Dependencies

- Depends on DC core type declarations and private hardware sequencer definitions.
- The implementation depends on DCE 11.0 and DCE 10.0 helpers, but callers of this header do not need those details.

## Integration Points

- DCE 6.0 resource construction includes this header to select the DCE 6.0 sequencer.
- The constructor is the boundary between resource setup and the HWSS callback tables used by later DC commit operations.

## Risks

- The narrow API means all DCE 6.0-specific behavior must be reached through installed callbacks, not through direct helper calls from other files.
- Prototype drift between the header, implementation, and resource caller would produce build failures.

## Test and Build Signals

- Build validation comes from compiling and linking DCE 6.0 resource code with `dce60_hwseq.c`.
- Runtime validation is indirect through DCE 6.0 display initialization and mode-set paths after the constructor installs callbacks.
