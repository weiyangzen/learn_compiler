# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_hwdb.h

## Purpose
Declares Verisilicon chip capability metadata and the identity lookup API.

## Important APIs/Data Structures
`struct vs_formats` stores a DRM format array and count. `struct vs_chip_identity` stores model, revision, customer id, display count, and pointer to supported formats. `vs_fill_chip_identity()` fills this structure from hardware registers.

## Control Flow
No executable control flow in the header. It defines the data returned by `vs_hwdb.c` and consumed during display controller probe and plane creation.

## Dependencies
Includes regmap and Linux types.

## Integration Points
Used by `vs_dc.h` as a field in `struct vs_dc`, by `vs_dc.c` to probe capabilities, and by `vs_primary_plane.c` to advertise plane formats.

## Risks
Capabilities are static and table-driven; unsupported new revisions will fail probe until added. The format pointer must outlive the DRM device, which is true for static arrays.

## Test/Build Signals
Compile validates declarations. Runtime validation is successful identity fill and correct format advertisement for the detected chip.
