# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_psr.h

## Purpose
This header declares the AMD DM PSR control surface for eDP links and streams.

## Important APIs/Data Structures
It defines `AMDGPU_DM_PSR_ENTRY_DELAY` and declares capability setup, link setup, enable, disable, global disable, allow-active query, and wait-disable helpers. The APIs operate on `dc_link`, `dc_stream_state`, and `amdgpu_display_manager`.

## Control Flow
Callers set capabilities on link discovery, configure PSR once a stream exists, enable PSR after display programming/static frame policy is established, and disable or wait-disable during modesets, power transitions, or operations that cannot tolerate PSR.

## Dependencies
The header includes `amdgpu.h` and relies on DC forward declarations provided by AMD display headers. Its implementation depends on DC and power helper internals.

## Integration Points
It is included by AMD DM display, connector, and power-management code that needs to coordinate PSR with stream state and global display-manager state.

## Risks
The header exposes control operations but not ownership or locking rules; callers must know when DC link/stream state is stable. `AMDGPU_DM_PSR_ENTRY_DELAY` is a policy constant and can diverge from implementation-specific timing calculations.

## Test/Build Signals
Successful builds validate declarations against `amdgpu_dm_psr.c`. Runtime validation comes from eDP PSR enable/disable sequences, active-allowed queries, and wait-disable behavior.
