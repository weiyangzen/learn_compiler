# Research: sources/linux/drivers/video/fbdev/aty/radeon_base.c

## Purpose

`radeon_base.c` is the main PCI framebuffer driver body for older ATI Radeon GPUs. It owns PCI device matching and registration, resource mapping, VRAM discovery, BIOS/PLL discovery, fbdev operation registration, mode validation/programming, palette handling, blanking, panning, EDID sysfs exposure, module parameters, and module init/exit. The file coordinates the helper modules declared in `radeonfb.h`: monitor probing, I2C/DDC probing, acceleration, power management, and optional backlight support.

## Important APIs and Data Structures

- `radeonfb_pci_table` maps ATI PCI IDs to `enum radeon_family` and chip flags such as `CHIP_HAS_CRTC2`, `CHIP_IS_MOBILITY`, and `CHIP_IS_IGP`.
- `struct radeonfb_info` from `radeonfb.h` is the private driver state. This file fills PCI pointers, MMIO/framebuffer mappings, chip identity, VRAM data, PLL data, monitor data, mode state, timers, and fbdev state.
- `struct radeon_regs` is the mode/state register image. `radeon_save_state()`, `radeonfb_set_par()`, `radeon_write_mode()`, and PM code all depend on this layout.
- fbdev callbacks in `radeonfb_ops` include `fb_check_var`, `fb_set_par`, `fb_setcolreg`, `fb_setcmap`, `fb_pan_display`, `fb_blank`, `fb_ioctl`, sync and accelerated drawing hooks.
- Register helpers exported through the header are implemented here: `_radeon_msleep()`, `_OUTREGP()`, `__INPLL()`, `__OUTPLL()`, `__OUTPLLP()`, `_radeon_fifo_wait()`, `radeon_engine_flush()`, and `_radeon_engine_idle()`.
- Module options include `noaccel`, `default_dynclk`, `nomodeset`, `mirror`, `force_dfp`, `ignore_edid`, `monitor_layout`, `force_measure_pll`, `nomtrr`, `panel_yres`, `mode_option`, and x86 PM options.

## Control Flow

Module load calls `radeonfb_init()`, which rejects globally disabled modesetting, parses built-in options when relevant, and registers `radeonfb_driver`. PCI probe enters `radeonfb_pci_register()`: it enables the device, allocates `fb_info` plus private state, initializes locks/timers, derives chip identity from `driver_data`, requests BAR 0 framebuffer and BAR 2 MMIO regions, maps MMIO, applies chip errata flags, performs PPC memory-map fixups when built, identifies VRAM, maps a bounded write-combined framebuffer aperture, locates BIOS/VBIOS, and discovers PLL parameters.

After low-level setup, probe creates I2C busses when enabled, initializes fbdev metadata via `radeon_set_fbinfo()`, probes displays through `radeon_probe_screens()`, builds modes through `radeon_check_modes()`, exposes EDID blobs in sysfs when available, saves the firmware mode into `init_state`, initializes PM through `radeonfb_pm_init()`, registers the framebuffer, enables write-combining if allowed, and initializes backlight support.

Mode validation goes through `radeonfb_check_var()`, which delegates monitor-aware matching to `radeon_match_mode()`, normalizes bpp/depth and bitfields, aligns virtual pitch for acceleration, bounds memory use against `mapped_vram`, and clamps offsets. `radeonfb_set_par()` computes CRTC, flat-panel, scaler, surface, pitch, and PLL register values into a fresh `struct radeon_regs`, stores it in `rinfo->state`, writes it with `radeon_write_mode()`, reinitializes acceleration, and updates `fb_fix_screeninfo`.

Display blanking uses `radeon_screen_blank()`, which idles the engine, updates CRTC DPMS bits, and then branches by monitor type for TMDS/DFP, LVDS/LCD delayed sequencing, or CRT fallback. Panning updates `CRTC_OFFSET` after boundary checks. Unregister reverses PM, sysfs, timers, framebuffer registration, mappings, EDID/mode databases, I2C busses, cmap, and private allocation.

## Dependencies

This file depends on Linux PCI, fbdev, sysfs binary attributes, aperture conflict removal, I/O mapping, write-combining, user-copy, timers, and optional PPC/Open Firmware support. Hardware constants come from `<video/radeon.h>` and `ati_ids.h`. EDID parsing uses `../edid.h`. It calls functions declared in `radeonfb.h` but implemented elsewhere: `radeon_probe_screens()`, `radeon_check_modes()`, `radeon_match_mode()`, `radeon_create_i2c_busses()`, `radeon_delete_i2c_busses()`, acceleration operations, `radeonfb_pm_init()`, `radeonfb_pm_exit()`, and backlight helpers.

## Integration Points

- PCI core: `struct pci_driver radeonfb_driver` owns probe/remove and PM ops.
- fbdev core: `register_framebuffer()`, `fb_ops`, cmap/modelist/monspec management, default I/O memory helpers, panning, blanking, and ioctl support.
- Monitor/I2C modules: probe invokes I2C setup before display probing so `radeon_monitor.c` can read EDID.
- PM module: probe initializes dynamic clocks and suspend capability; remove exits PM; PCI driver binds `radeonfb_pci_pm_ops` when PM is enabled.
- sysfs: exposes `edid1` and `edid2` binary attributes under the PCI device when EDID was captured.
- Architecture firmware: x86 legacy VBIOS scan, PPC/SPARC OF clock/properties, and PPC memory remapping/backlight hooks are conditionally integrated.

## Risks

- Hardware programming is order-sensitive. PLL writes, LVDS timers, and flat-panel power sequencing rely on specific delays and errata paths.
- `radeon_probe_pll_params()` disables local IRQs while measuring scanout timing; bad hardware reads or timing changes can return invalid PLL data.
- Probe error unwinding spans many resources; changes must preserve cleanup order for ROM, MMIO, framebuffer mappings, I2C busses, cmap, EDID, and `fb_info`.
- `mapped_vram` may be smaller than physical VRAM, so mode validation must continue to use `mapped_vram` for visible framebuffer bounds.
- `radeon_screen_blank()` may be called during panic/oops paths; `_radeon_msleep()` has special no-schedule behavior for that reason.
- `force_dfp` and `panel_yres` are module parameters but are not meaningfully used in this file, which can mislead users or future maintainers.

## Test and Build Signals

- Build coverage depends on Kconfig combinations: `CONFIG_FB_RADEON`, `CONFIG_FB_RADEON_I2C`, `CONFIG_PM`, `CONFIG_X86`, `CONFIG_PPC`, `CONFIG_SPARC`, `CONFIG_BOOTX_TEXT`, and backlight options.
- Compile signals include exported prototypes matching `radeonfb.h`, valid fbdev callback signatures, and no missing register constants from `<video/radeon.h>`.
- Runtime probe signals include PCI enable/resource mapping success, printed PLL source, detected VRAM size/type, monitor type logs, framebuffer registration success, and optional EDID sysfs file creation.
- Functional signals include successful mode changes through fbdev, palette updates in 8/15/16/24/32 bpp paths, panning within virtual resolution, blank/unblank without panel hangs, and suspend/resume handoff through `radeon_pm.c`.
