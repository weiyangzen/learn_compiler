# Research: sources/linux/drivers/gpu/drm/vmwgfx/device_include/svga3d_reg.h

## Purpose
This umbrella header gathers all SVGA3D hardware definition headers needed by vmwgfx users of the 3D protocol.

## Important APIs/data structures
- Includes `svga_reg.h`, `svga3d_types.h`, `svga3d_limits.h`, `svga3d_cmd.h`, `svga3d_dx.h`, and `svga3d_devcaps.h`.
- The include guard is `_SVGA3D_REG_H_`.

## Control flow
There is no runtime control flow. Compile-time inclusion order provides base SVGA definitions before SVGA3D types, limits, commands, DX records, and devcaps.

## Dependencies
The header depends on all included device-include headers being self-consistent under this aggregation order.

## Integration points
vmwgfx implementation files can include this one header to access the complete SVGA3D protocol surface. It is the central integration point for command construction, validation, capability discovery, and surface metadata.

## Risks
Because it aggregates many ABI headers, changes in include order can expose hidden dependencies or duplicate declarations. It also broadens compile dependencies for any file that includes it.

## Test/build signals
Build signal is successful compilation of vmwgfx translation units that include `svga3d_reg.h` without direct inclusion of the individual component headers. Header dependency issues usually appear as unknown type or macro errors.
