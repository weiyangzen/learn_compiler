# Research: sources/linux/drivers/video/fbdev/riva/fbdev.c

## Purpose
`fbdev.c` is the main fbdev-facing driver for NVIDIA RIVA/TNT/TNT2/GeForce-era PCI display adapters. It owns PCI device matching, framebuffer allocation and registration, mode validation, VGA/RIVA mode programming, color maps, panning, blanking, hardware cursor support, optional backlight support, EDID discovery, and accelerated fb operations.

## Important APIs/Data Structures
The main public integration object is `riva_fb_ops`, with fbdev callbacks for open/release, mode checks, mode setting, color registers, panning, blanking, fillrect, copyarea, imageblit, cursor, sync, mmap, and I/O memory access. `rivafb_pci_tbl` enumerates supported PCI device IDs. `rivafb_fix`, `rivafb_default_var`, and `reg_template` provide fixed fb metadata, default mode values, and VGA register templates. The private state is `struct riva_par` from `rivafb.h`; this file reads and writes `par->riva`, `initial_state`, `current_state`, EDID, CRTC selection, flat-panel state, palettes, refcount, and cursor state.

## Control Flow
`module_init(rivafb_init)` checks `fb_modesetting_disabled("rivafb")`, parses non-module boot options, and registers `rivafb_driver`. `rivafb_probe()` removes conflicting apertures, allocates `fb_info`, enables PCI, requests BARs, maps MMIO and VRAM, selects architecture, calls `riva_common_setup()`, discovers memory and max dot clock, reads EDID, configures `fb_info`, registers the framebuffer, and optionally registers a backlight device. Runtime mode setting flows through `rivafb_check_var()` to normalize bpp and monitor timings, `rivafb_set_par()` to unlock VGA/RIVA registers and call `riva_load_video_mode()`, and `riva_load_video_mode()` to derive VGA CRTC fields plus `RIVA_HW_STATE` through `CalcStateExt()` before loading registers.

## Dependencies
The file depends on Linux PCI, fbdev, aperture, backlight, Open Firmware EDID, VGA save/restore on x86, architecture write-combine helpers, and the local `rivafb.h`/`nvreg.h` contracts. It delegates low-level hardware setup and mode-state programming to function pointers in `RIVA_HW_INST`, primarily `LoadStateExt`, `UnloadStateExt`, `LockUnlock`, `SetStartAddress`, `ShowHideCursor`, and `Busy`. Optional I2C EDID discovery depends on `CONFIG_FB_RIVA_I2C` helpers from `rivafb-i2c.c`.

## Integration Points
The fbdev core enters via `riva_fb_ops`, while the PCI core enters via `rivafb_probe()` and `rivafb_remove()`. Hardware acceleration integrates through RIVA FIFO objects (`Rop`, `Patt`, `Clip`, `Bitmap`, `Blt`) and the `RIVA_FIFO_FREE` macro. EDID integration feeds `fb_edid_to_monspecs()`, `fb_videomode_to_modelist()`, and `fb_find_mode()`. Module parameters and boot options expose `noaccel`, `flatpanel`, `forceCRTC`, `nomtrr`, `strictmode`, `backlight`, and an optional mode string.

## Risks
The probe and cleanup paths manage several resources in sequence, so missing unwind steps can leak mappings, I2C adapters, write-combine cookies, or framebuffers. Mode programming combines VGA register templates, flat-panel special cases, dual-head ownership, and architecture-specific state, making regressions hardware-specific. Acceleration paths assume valid FIFO readiness and use raw MMIO writes; incorrect dimensions, pitches, or palette conversions can corrupt display memory. `riva_get_edidinfo()` assumes `par->EDID` can be passed to EDID helpers even when EDID discovery failed, so callers must preserve current expectations.

## Test/Build Signals
Build signal is successful compilation with `CONFIG_FB_RIVA`, with additional coverage under `CONFIG_FB_RIVA_I2C`, `CONFIG_FB_RIVA_BACKLIGHT`, `CONFIG_X86`, and Open Firmware configurations. Runtime signals include successful PCI probe logging the NV architecture/id and framebuffer size, valid EDID mode selection or fallback mode, `register_framebuffer()` success, mode switches through fbset, working panning and blanking, correct cursor rendering, and accelerated fill/copy/image operations unless `noaccel` or NV30 disables acceleration.
