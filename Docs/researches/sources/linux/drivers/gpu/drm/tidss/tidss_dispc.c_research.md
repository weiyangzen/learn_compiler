# Research: sources/linux/drivers/gpu/drm/tidss/tidss_dispc.c

## Purpose
Implements the TI DSS display controller hardware layer for TIDSS. It describes SoC-specific DISPC capabilities, maps register resources, validates modes and planes, programs video ports, overlays, planes, scaling, CSC, gamma, CTM, clocks, IRQ enables/status, runtime PM, reset, and hardware initialization.

## Important APIs/Data Structures
Key exported APIs include `dispc_init`, `dispc_runtime_resume`, `dispc_vp_prepare`, `dispc_vp_setup`, `dispc_plane_check`, `dispc_plane_setup`, `dispc_set_irqenable`, and `dispc_read_and_clear_irqstatus`. `struct dispc_device` holds mapped register bases, clocks, feature data, format lists, gamma tables, and errata. Static `dispc_features` instances encode K2G, AM62x, AM65x, and J721E differences.

## Control Flow
Probe calls `dispc_init`, which builds the DISPC object, applies errata, maps common/VID/OVR/VP resources, gets clocks, allocates gamma tables, and soft-resets hardware. Runtime resume enables `fclk`, checks reset state, applies initial plane/VP setup, and restores IRQ enables. Atomic KMS paths call VP and plane setup functions to program timing, bus width, scaling coefficients, DMA addresses, pixel format, alpha, and color conversion.

## Dependencies
Depends on Linux clock, DMA, regmap, syscon, PM runtime, SoC matching, I/O access, and DRM format/framebuffer/color helpers. It includes local TIDSS CRTC, plane, IRQ, driver, register, and scale-coefficient headers.

## Integration Points
`tidss_drv.c` owns lifecycle and PM hooks. `tidss_kms.c`, `tidss_crtc.c`, `tidss_plane.c`, `tidss_irq.c`, and `tidss_oldi.c` consume the exported hardware APIs. Device tree resource names must match feature table names.

## Risks
Register offsets are selected through a global `dispc_common_regmap`, so wrong feature data corrupts all common register access. Mode and scaling checks must match hardware limits. OLDI, J721E routing, YUV errata, and IRQ translation are SoC-sensitive. Clock tolerance is only warned in some paths.

## Test/Build Signals
Build requires the TIDSS objects and DRM/KMS headers. Useful signals are successful probe, valid resource/clock lookup, no reset timeout, no unsupported CSC/scaling logs, stable vblank/frame-done IRQs, and no FIFO underflow or sync-lost reports.
