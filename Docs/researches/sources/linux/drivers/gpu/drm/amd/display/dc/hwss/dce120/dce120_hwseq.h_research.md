# Research: sources/linux/drivers/gpu/drm/amd/display/dc/hwss/dce120/dce120_hwseq.h

## Purpose

This header exposes the DCE 12.0 hardware sequencer constructor and the DCE 12.1 xGMI status helper. It is the public interface used by DCE 12.0 resource code and related clock-management code.

## Important APIs and Data Structures

- `dce120_hw_sequencer_construct(struct dc *dc)` installs DCE 12.0-specific HWSS callbacks on top of the DCE 11.0 base.
- `dce121_xgmi_enabled(struct dce_hwseq *hws)` reports whether xGMI is enabled by inspecting hardware registers in the implementation.
- The header includes `core_types.h` and `hw_sequencer_private.h`.
- It forward-declares `struct dc`; `struct dce_hwseq` is available through the included private sequencer header.

## Control Flow

The header has no executable flow. It establishes the external calls into `dce120_hwseq.c`: one for construction and one for xGMI detection.

## Dependencies

- Depends on DC core and private hardware sequencer type definitions.
- The implementation requires DCE 12.0 register headers and DCE 11.0/DCE 10.0 helper implementations, but this header keeps callers insulated from those details.

## Integration Points

- DCE 12.0 resource construction uses `dce120_hw_sequencer_construct()` to populate `dc->hwss` and `dc->hwseq->funcs`.
- DCE 12.0 clock manager code calls `dce121_xgmi_enabled()` to branch on xGMI state.

## Risks

- The include guard closing comment names `__DC_HWSS_DCE112_H__`, which is stale. It is only a comment, but it can mislead readers.
- `dce121_xgmi_enabled()` takes `struct dce_hwseq *`; callers must pass a fully constructed hardware sequencer with valid register tables.
- Prototype changes affect both resource construction and clock manager integration.

## Test and Build Signals

- Build validation comes from successful compilation of DCE 12.0 resource and clock manager users.
- Runtime validation for the constructor is display initialization on DCE 12 hardware; runtime validation for xGMI is correct clock manager behavior on systems with and without xGMI.
