# Research: sources/linux/drivers/gpu/drm/vmwgfx/device_include/svga3d_limits.h

## Purpose
This header centralizes SVGA3D resource and shader limits used by command, type, and DX definitions.

## Important APIs/data structures
- Defines maximum context IDs, surface IDs, render targets, UAV views, simultaneous RT/UAV bindings, shader IDs, simultaneous shaders, texture units, lights, video processor samplers, shader memory, thread groups, clip planes, texture coordinates, surface faces, surface array size, vertex arrays, primitive ranges, and samples.
- Defines host-backed surface maximum size and sandbox data size ranges.

## Control flow
There is no runtime control flow. The macros constrain static array sizes, validation decisions, and capability exposure in other headers and implementation files.

## Dependencies
The file relies on byte-size macros such as `MBYTES_2_BYTES()` and `GBYTES_2_BYTES()` being available through include chains that include `vm_basic_types.h` or related definitions.

## Integration points
`svga3d_cmd.h`, `svga3d_dx.h`, and `svga3d_reg.h` include or aggregate these limits. vmwgfx validation and resource managers use the same constants to size arrays and reject out-of-range commands.

## Risks
Changing a limit can alter ABI-visible struct sizes, especially arrays embedded in context or command records. Some macros depend on size-conversion helpers not declared directly in this header, so standalone inclusion can be fragile.

## Test/build signals
Build signals are successful compilation of headers that include these macros in array declarations. Runtime signals include validation enforcing maximum IDs, surface dimensions, shader memory size, UAV counts, and vertex-array counts.
