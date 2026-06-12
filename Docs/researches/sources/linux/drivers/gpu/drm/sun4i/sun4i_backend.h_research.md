# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_backend.h

## Purpose
`sun4i_backend.h` defines the register map, bitfields, constants, state structure, and exported helper prototypes for the Allwinner legacy display backend.

## Important APIs/Data Structures
The header provides register offsets and macros for module control, background color, display/layer size, coordinates, line width, framebuffer address, register-load control, layer attributes, YUV controls, coefficients, output color correction, sprite/gamma tables, and pipe offsets. It defines limits such as `SUN4I_BACKEND_NUM_LAYERS`, `SUN4I_BACKEND_NUM_FRONTEND_LAYERS`, and `SUN4I_BACKEND_NUM_YUV_PLANES`. `struct sun4i_backend` embeds `struct sunxi_engine`, stores an optional frontend pointer, resets, bus/module/RAM/SAT clocks, a frontend teardown spinlock, and quirks.

## Control Flow
Layer code and backend implementation use these macros to update hardware registers. Consumers convert from `struct sunxi_engine` to `struct sun4i_backend` with `engine_to_sun4i_backend()` before accessing backend-specific fields.

## Dependencies
The header depends on Linux clock, list, OF, regmap, reset APIs, and the local `sunxi_engine.h` abstraction. Function prototypes refer to DRM plane and framebuffer concepts through including C files.

## Integration Points
`sun4i_backend.c` implements the declared helpers, and layer/CRTC code call them through the engine abstraction. The register definitions are the contract between DRM plane state and backend MMIO programming.

## Risks
Register macros pack signed or bounded coordinates into unsigned bitfields, so callers must validate sizes/positions before writing. The backend limits are fixed to legacy hardware assumptions and should not be reused for DE2 mixer paths.

## Test/Build Signals
Compile-time validation comes from backend and layer objects using the same macros. Runtime signals include correct layer placement, format selection, YUV conversion, register-load completion, and no unexpected high-address truncation in framebuffer address registers.
