# Research: sources/linux/drivers/video/fbdev/via/viafbdev.c

## Purpose
`viafbdev.c` is the main fbdev front end for VIA UniChrome/Chrome9 hardware. It parses module/boot parameters, allocates and registers framebuffer devices, validates and applies modes, implements fb_ops, exposes private ioctls, manages procfs output routing, probes aux I2C buses, and registers fbdev PM hooks.

## Important APIs/Data Structures
Key objects include global mode/module parameters, `supported_odev_map[]`, `pseudo_pal`, `viafb_ops`, and `viafb_fb_pm_hooks`. Major functions include `viafb_check_var()`, `viafb_set_par()`, `viafb_ioctl()`, accelerated `fillrect/copyarea/imageblit/cursor`, procfs handlers, `parse_mode()`, `via_fb_pci_probe()`, `via_fb_pci_remove()`, `viafb_init()`, and `viafb_exit()`.

## Control Flow
Initialization validates options, then PCI probe allocates `fb_info` plus shared state, probes I2C aux buses, parses LCD/DVI ports, initializes chip info, sets memory accounting, configures acceleration, picks default modes, optionally allocates a second fb for dual-fb mode, validates vars, registers framebuffers, creates procfs, initializes DAC, and registers PM hooks. `fb_set_par` updates fix/depth/device settings, calls `viafb_setmode()`, and pans. Ioctl dispatch handles legacy info, hotplug, SAMM, output toggles, gamma, and panel stubs.

## Dependencies
It depends on Linux fbdev, module, procfs, seq_file, slab, VIA core/I2C headers, and many driver headers through `global.h`.

## Integration Points
`via-core.c` calls `viafb_init/exit` and `via_fb_pci_probe/remove`. It integrates with `lcd.c`, DVI helpers, `via_aux.c`, acceleration helpers, modesetting helpers, and procfs.

## Risks
Large global state surface and legacy ABI make concurrency and compatibility fragile. Many ioctl/procfs operations mutate hardware state without obvious central locking. Error unwinding is complex, especially with optional dual framebuffer allocation.

## Test/Build Signals
Build varies with `MODULE`, `CONFIG_PM`, and `CONFIG_FB_VIA_DIRECT_PROCFS`. Runtime tests should cover module params, single/dual framebuffer registration, mode changes, panning, acceleration fallback, private ioctls, procfs output routing, suspend/resume, and remove paths.
