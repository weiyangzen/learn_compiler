# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dpia.h

## Purpose
Declares the DPIA HWSS getter and availability predicate, plus DPIA DIG mode constants used by the implementation.

## Important APIs/Data Structures
- Defines `DIG_SST_MODE` as `0` and `DIG_MST_MODE` as `5`.
- Declares `get_dpia_link_hwss()` and `can_use_dpia_link_hwss()`.
- Includes `link_hwss.h` for `struct link_hwss`, `struct dc_link`, and `struct link_resource`.

## Control Flow
- No runtime control flow; this file provides compile-time constants and function declarations.

## Dependencies
- Consumed by `link_hwss_dpia.c` and HWSS selection code.
- Depends on the link HWSS type declarations and the broader AMD DC link data structures.

## Integration Points
- The DIG mode constants are passed into DPIA encoder callbacks to distinguish SST from MST.
- The predicate participates in selection of the USB4/DPIA-specific HWSS path.

## Risks
- Constants must remain synchronized with hardware/firmware expectations for DIG modes.
- Header offers only a coarse availability predicate; deeper runtime callback availability is handled later and can still fail.

## Test/Build Signals
- Compile success validates the declarations against the implementation.
- Functional signals come from DPIA link enable/disable and MST operation.
