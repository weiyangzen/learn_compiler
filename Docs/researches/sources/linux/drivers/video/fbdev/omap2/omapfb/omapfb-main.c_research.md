# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/omapfb-main.c

## Purpose
`omapfb-main.c` is the core OMAP2/3 fbdev driver. It binds the `omapfb` platform device, discovers OMAP DSS displays, overlays, and managers, allocates framebuffer memory, initializes `fb_info` instances, programs DSS overlays from fbdev state, and exposes the main fbdev callbacks for mode setting, panning, mmap, color maps, blanking, and ioctl dispatch.

## Important APIs/Data Structures
- Module parameters: `mode`, `vram`, `rotate`, `vrfb`, `mirror`, `auto_update`, and `auto_update_freq` tune default display modes, memory allocation, rotation behavior, and manual-display refresh policy.
- `omapfb_colormodes[]` maps fbdev `fb_var_screeninfo` bitfields and nonstandard YUV tags to DSS `enum omap_color_mode` values.
- Exported/local integration APIs include `set_fb_fix()`, `check_fb_var()`, `dss_mode_to_fb_mode()`, `omapfb_setup_overlay()`, `omapfb_apply_changes()`, `omapfb_realloc_fbmem()`, `omapfb_start_auto_update()`, and `omapfb_stop_auto_update()`.
- `omapfb_ops` wires the driver into fbdev with default I/O-memory read/write/draw helpers plus driver-specific `fb_ioctl`, `fb_check_var`, `fb_set_par`, `fb_pan_display`, `fb_mmap`, `fb_setcolreg`, `fb_setcmap`, and `fb_blank`.
- Memory state lives in `struct omapfb2_mem_region` from `omapfb.h`; per-fb overlay state lives in `struct omapfb_info`.

## Control Flow
- Probe defers until DSS is initialized, allocates `struct omapfb2_device`, initializes DSS compatibility, collects DSS devices with drivers, records overlays/managers, chooses a default display, connects displays, assigns overlays to the default manager, optionally parses default modes or EDID best mode, creates framebuffers, applies manager configuration, initializes the default display, and creates sysfs files.
- Framebuffer creation allocates `CONFIG_FB_OMAP2_NUM_FBS` `fb_info` objects, assigns memory regions and default rotation/mirror options, attaches initial overlays, allocates memory for fb0 or explicitly requested framebuffers, initializes fb state, clears memory, registers fbdev devices, applies overlay state, and enables fb0's first overlay.
- Mode validation converts fbdev color mode to DSS mode, checks overlay support, clamps geometry to OMAP bounds, verifies memory fit, adjusts offsets, and imports physical dimensions/timings from the connected display when available.
- `fb_set_par` updates fixed info, prepares VRFB rotation when requested, and reapplies overlay settings. `fb_pan_display` updates offsets and reapplies overlays. `fb_mmap` maps the framebuffer physical range with write-combine protection and tracks active mappings.
- Display auto-update uses a delayed work item per manual-update display; the worker syncs, updates the full display rectangle, and requeues at the configured frequency.
- Remove tears down sysfs, unregisters framebuffers, disables overlays/displays, frees framebuffer memory and VRFB contexts, disconnects displays, destroys the auto-update workqueue, and uninitializes DSS compatibility.

## Dependencies
- Linux fbdev, DMA mapping, vmalloc/mm, platform driver, module parameter, device, and memory mapping APIs.
- OMAP DSS interfaces from `<video/omapfb_dss.h>` and OMAP fb/VRFB interfaces from `<linux/omapfb.h>` and `<video/omapvrfb.h>`.
- Local header `omapfb.h` for shared state, locks, and prototypes.
- External implementation of `omapfb_ioctl()` is declared in `omapfb.h` but not defined in this file.

## Integration Points
- Registers as platform driver `omapfb` and module alias `platform:omapfb`.
- Consumes DSS device driver callbacks such as `connect`, `disconnect`, `enable`, `disable`, `get_resolution`, `get_timings`, `set_timings`, `check_timings`, `read_edid`, `update`, `sync`, and `enable_te`.
- Programs `struct omap_overlay_info` through overlay callbacks and applies changes through overlay managers.
- Creates per-fb sysfs controls via `omapfb_create_sysfs()`.
- Uses VRFB helper exports to reserve contexts, calculate required physical memory, set up rotation, and map virtual rotation views.

## Risks
- VRFB reconfiguration can unmap and remap the zero-degree view; comments note that changing VRFB setup while the framebuffer is mmapped should not be allowed, making mmap lifetime and sysfs/mode changes sensitive.
- Several fixed-size arrays allow up to 10 fbs, displays, overlays, and managers; this assumes DSS enumeration stays within those bounds.
- Overlay assignment and mode changes require correct locking and active memory-region references; missed lock coverage could race sysfs, mmap, or fbdev callbacks.
- Error recovery in allocation/reallocation attempts to restore old memory but can still leave a framebuffer cleared or disabled after failures.
- Legacy fbdev and OMAP DSS APIs are tightly coupled to hardware callbacks, so build coverage alone does not validate real display behavior.

## Test/Build Signals
- Build requires the OMAP2 fbdev/DSS configuration and the VRFB symbols when `vrfb` support is used.
- Useful runtime signals are successful `omapfb_probe`, `register_framebuffer`, sysfs creation, default display mode log, and absence of DSS apply/update errors.
- Behavioral checks should cover `fbset` mode changes, `mmap` users, pan display, blank/unblank, sysfs `size`, `mirror`, `overlays`, `overlays_rotate`, `rotate_type`, and manual-display auto-update.
- VRFB-specific checks should verify rotated overlay addresses, required memory sizing, YUV handling, and cleanup of VRFB mappings/contexts.
