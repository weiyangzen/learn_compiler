# Research: sources/linux/drivers/gpu/drm/sti/sti_compositor.h

## Purpose
`sti_compositor.h` declares the compositor-private topology shared by the STi DRM display pipeline. It captures subdevice descriptors, compositor clocks/resets, mixer/VID arrays, VTG references, and the debugfs entry point.

## Important APIs/Data Structures
Key constants are `WAIT_NEXT_VSYNC_MS`, `STI_MAX_MIXER`, `STI_MAX_VID`, and `MAX_SUBDEV`. `enum sti_compositor_subdev_type` classifies mixer, GDP, VID, and cursor components. `struct sti_compositor_subdev_descriptor` records type, ID, and register offset. `struct sti_compositor_data` stores the SoC descriptor table. `struct sti_compositor` stores the runtime device, register base, clocks, resets, mixers, VID blocks, VTGs, and vblank notifiers. The only declared function is `sti_compositor_debugfs_init()`.

## Control Flow
The header itself has no executable control flow. It defines the state populated by compositor probe/bind and then consumed by CRTC and plane paths during mode setting, vblank registration, and debugfs setup.

## Dependencies
It includes Linux clock/kernel headers and local mixer and plane headers. The fields also depend on reset-control and VTG types through declarations included transitively by the C source.

## Integration Points
`sti_drv.h` stores a pointer to `struct sti_compositor` in DRM private data. `sti_crtc.c` uses clocks, mixers, VTGs, and notifier arrays from this structure. `sti_gdp.c` and `sti_hqvdp.c` use compositor VTG references to synchronize plane updates.

## Risks
The fixed array sizes (`STI_MAX_MIXER`, `STI_MAX_VID`, `MAX_SUBDEV`) must remain aligned with SoC data tables. Adding another SoC or subdevice without updating these bounds would risk silent truncation or out-of-bounds writes in creation loops.

## Test/Build Signals
Build signals are type correctness across compositor, CRTC, mixer, VID, and VTG users. Runtime validation is indirect: component bind should populate arrays within bounds, vblank notifiers should resolve by pipe index, and debugfs initialization should iterate only valid array entries.
