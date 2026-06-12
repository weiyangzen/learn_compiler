# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_replay.h

## Purpose
This header declares AMD DM Panel Replay capability and control APIs.

## Important APIs/Data Structures
It defines `enum replay_enable_option` bit flags for static screen, MPO video, full-screen video, general UI, and coasting variants. It declares link support, capability setup, link setup, enable, disable, and global disable helpers.

## Control Flow
Callers first test support and set replay capabilities during connector/link discovery, then set up the link before enabling replay on a stream. Disable APIs are used for stream teardown, modesets, and global transitions.

## Dependencies
The header includes `amdgpu.h` and references `dc_link`, `dc_stream_state`, `amdgpu_dm_connector`, and `amdgpu_display_manager` types.

## Integration Points
It is used by AMD DM link and atomic code that coordinates replay with eDP panel state, FreeSync capability, and DMUB support.

## Risks
The enable-option enum encodes firmware-facing policy bits; values must remain compatible with the DC/DMUB replay implementation. The declaration `amdgpu_dm_replay_enable(struct dc_stream_state *stream, bool enable)` names the boolean differently from the implementation's `wait` parameter, which can confuse callers even though the type matches.

## Test/Build Signals
Successful builds validate prototypes. Runtime validation comes from replay capability detection and enable/disable transitions on supported eDP panels.
