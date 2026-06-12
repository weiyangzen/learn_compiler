# Research: sources/linux/drivers/gpu/drm/i915/vlv_iosf_sb.h

## Purpose
This header defines the IOSF sideband unit namespace and public access API for Valleyview/Cherryview i915 code.

## Important APIs/data structures
`enum vlv_iosf_sb_unit` lists sideband targets: BUNIT, CCK, CCU, DPIO, DPIO_2, FLISDSI, GPIO, NC, and PUNIT. Public functions initialize/finalize state, acquire/release unit locks, and perform read/write transactions.

## Control flow
Callers initialize driver state, acquire a unit mask, perform reads or writes against specific units and addresses, then release the same units. Cleanup runs during driver teardown.

## Dependencies
The header includes Linux types and forward-declares `drm_device` and `drm_i915_private`.

## Integration points
This API is consumed by VLV/CHV platform code needing sideband access for power, clock, display, or media control.

## Risks
The API requires external discipline: read/write functions depend on a prior matching `vlv_iosf_sb_get()` and do not carry a scoped lock object.

## Test/build signals
Compilation verifies enum and function visibility. Runtime signal is WARN-free use in platform paths and successful sideband transaction completion.
