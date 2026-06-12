# Research: sources/linux/drivers/gpu/drm/vmwgfx/device_include/svga3d_types.h

## Purpose
This header defines the core SVGA3D scalar types, resource IDs, geometry structs, surface formats, surface flags, render-state enums, shader/query enums, OTable/COTable types, MOB formats, and frame update identifiers shared by SVGA3D commands.

## Important APIs/data structures
- Basic aliases include `SVGA3dResourceType`, `SVGABool8`, `SVGA3dBool`, `SVGA3dColor`, and `SVGA3dSurfaceId`.
- Packed geometry structs include rectangles, boxes, points, sizes, colors, surface image IDs, and query result unions.
- `SVGA3dSurfaceFormat` enumerates legacy, DX, depth/stencil, compressed, YUV, typeless, integer, normalized, float, and BC formats.
- Surface flag macros describe hints, bind flags, staging, screen targets, multisample, UAV, raw views, logic ops, and validation masks.
- Enums define format ops, render states, blend/depth/stencil functions, texture state, vertex declaration fields, primitive types, transforms, shader types, query types, transfer types, OTable/COTable types, MOB formats, multisample modes, and frame update types.

## Control flow
There is no executable control flow. The header provides ABI constants and packed record layouts consumed by command definitions and validation code.

## Dependencies
It includes `vm_basic_types.h` for fixed-width aliases, `Bool`, physical page number types, and max-value macros. It also relies on exact C bitfield and packed struct layout for host-facing ABI records.

## Integration points
`svga3d_cmd.h`, `svga3d_dx.h`, `svga3d_devcaps.h`, and `svga3d_surfacedefs.h` build on these definitions. vmwgfx resource, surface, shader, query, and validation code use these enums and masks to interpret userspace and host protocol data.

## Risks
Enum values and flag bits are ABI-visible and must remain stable. Surface flag masks encode validation policy, so edits can permit invalid host resources or reject valid ones. Duplicate enum values are intentional compatibility artifacts in places and should not be cleaned up without protocol review.

## Test/build signals
Build signals are successful inclusion by all SVGA3D headers. Runtime signals include validation of surface format/flag combinations, shader-type limits, query result handling, OTable/COTable allocation, and command acceptance against the declared enum values.
