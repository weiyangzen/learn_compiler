# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_backend.c

## Purpose
`sun4i_backend.c` drives the legacy Allwinner Display Engine backend. It provides the `sunxi_engine` implementation for layer composition, format programming, optional frontend routing/scaling, color conversion, atomic state validation, and component binding.

## Important APIs/Data Structures
Private quirks are held in `struct sun4i_backend_quirks`, covering output muxing and lowest-plane alpha support. Public backend helpers update layer enable, coordinates, formats, frontend input format, buffers, z-position, and cleanup. `sun4i_backend_engine_ops` plugs backend operations into the generic `sunxi_engine` callbacks. `struct sun4i_backend` itself is declared in the header and stores clocks, reset, frontend pointer, locks, and quirks.

## Control Flow
Atomic checking evaluates each active plane, decides whether the frontend is required for unsupported backend formats or scaling, counts alpha/YUV/frontend planes, sorts by normalized zpos, assigns backend pipes, and rejects unsupported combinations. Plane update helpers write size, coordinates, format, alpha, YUV coefficients, DMA addresses, and z/pipe selection. Atomic begin waits for pending register loads to clear, commit triggers register load, and mode set writes display size plus interlace state. Bind discovers the backend ID from OF graph, finds the matching frontend, maps registers, enables reset/clocks, initializes SAT resources on A33, clears undefined registers, enables the backend, and optionally selects backend-to-TCON output.

## Dependencies
The file depends on component framework, OF graph, resets, clocks, regmap MMIO, DRM atomic/plane/framebuffer helpers, DMA GEM helpers, and local `sun4i_frontend`, `sun4i_layer`, `sunxi_engine`, and `sun4i_drv` interfaces.

## Integration Points
The backend is added to `sun4i_drv.engine_list` during bind and exposes `sunxi_engine_ops` to CRTC and layer code. It can use one linked frontend for scaling or format conversion and feeds a TCON selected by device-tree topology and backend quirks.

## Risks
Hardware alpha composition has non-obvious pipe limits, and the validation code encodes those assumptions. Only one YUV plane and one frontend-routed plane are supported. Multi-planar YUV in the backend is not implemented. The frontend teardown vblank quirk relies on spinlock-protected state to avoid visual artifacts.

## Test/Build Signals
Build requires `CONFIG_DRM_SUN4I_BACKEND`. Runtime tests should cover RGB and packed YUV planes, scaling through frontend, zpos/alpha combinations, register commit timing, backend output muxing, A33 SAT resources, and clean component bind/unbind.
