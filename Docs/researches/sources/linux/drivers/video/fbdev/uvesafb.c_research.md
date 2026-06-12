# Research: sources/linux/drivers/video/fbdev/uvesafb.c

## Purpose
`uvesafb.c` implements a VBE 2.0+ framebuffer driver that can call video BIOS services from protected Linux by delegating real-mode work to the `v86d` userspace helper over the connector netlink interface. It supersets the simpler boot-time VESA framebuffer by discovering VBE modes, EDID monitor limits, optional protected-mode interface hooks, palette control, blanking, panning, and sysfs reporting at runtime.

## Important APIs/data structures
The driver registers a platform driver named `uvesafb` and exposes `struct fb_ops uvesafb_ops` with open/release, colormap, panning, blanking, mode validation, and mode setting callbacks. `struct uvesafb_par` stores VBE info blocks, mode lists, selected mode index, CRTC data, PMI pointers, saved VBE state, MTRR handle, and mode policy flags. `struct uvesafb_ktask` wraps `struct uvesafb_task`, a completion, ack number, and optional transfer buffer for BIOS helper calls.

The key helper APIs are `uvesafb_exec()` for connector requests, `uvesafb_vbe_init()` for VBE/EDID/modelist discovery, `uvesafb_vbe_init_mode()` for choosing the initial mode, `uvesafb_set_par()` for VBE mode switching, `uvesafb_setpalette()` for DAC programming, and the sysfs attributes `vbe_version`, `vbe_modes`, OEM strings, `nocrtc`, and driver attribute `v86d`.

## Control flow
Module init parses `video=uvesafb:` options for built-in use, registers a connector callback, registers the platform driver, creates a synthetic `uvesafb` platform device, and installs the `v86d` driver attribute. Probe allocates `fb_info`, initializes VBE state through `v86d`, builds a modelist from VBE modes, VESA modedb entries, and EDID modes, chooses a mode, allocates a 256-entry cmap, computes framebuffer memory size, reserves VGA I/O and LFB memory, enables write-combining, maps the LFB, registers fbdev, and creates per-device sysfs attributes.

BIOS calls flow through `uvesafb_exec()`: it packages register state and an optional buffer into `struct cn_msg`, stores the task in `uvfb_tasks[seq]`, sends it to userspace, optionally starts `v86d` on `-ESRCH`, waits for completion unless the task requests helper exit, and clears the task slot. `uvesafb_cn_callback()` validates privilege, sequence, ack, and buffer sizes before copying results into the kernel task and completing it.

Mode setting finds an exact VBE mode for the requested resolution/depth, builds optional VBE 3.0 CRTC timing data from `fb_var_screeninfo`, calls VBE function `0x4f02`, retries with BIOS default timings if custom timings fail, updates line length/visual, and tries to switch 8bpp DAC width to 8 bits. Open/release saves/restores VBE state around first/last users and attempts to restore text mode on final release.

## Dependencies
The file depends on fbdev core APIs, connector netlink, `v86d`, VBE/uvesafb UAPI types from `<video/uvesafb.h>`, EDID parsing, VESA modedb helpers, x86 VGA register helpers when available, architecture write-combining APIs, and platform-device plumbing. PMI paths are only enabled on 32-bit x86 and are disabled when NX protection makes executing BIOS PMI code unsafe.

## Integration points
It integrates with the system framebuffer stack as a platform fbdev driver rather than a PCI driver. The connector channel uses `CN_IDX_V86D`/`CN_VAL_V86D_UVESAFB`, so the installed userspace helper must understand the `uvesafb_task` protocol. Sysfs exposes discovered VBE metadata to userspace, fbcon consumes the registered framebuffer, and module parameters or boot options control scrolling, CRTC timing, EDID use, memory remapping, MTRR/write-combining, blanking, forced VBE mode, and helper path.

## Risks
The driver trusts firmware-reported mode lists, physical LFB addresses, EDID data, and optional PMI entry points, so malformed firmware can cause failed modes, bad timing, or unsafe register behavior. `uvesafb_exec()` serializes task slots with a mutex but uses a static sequence slot array; timeout or helper mismatch can leave operations failed until the slot is cleared. The `nocrtc` sysfs store accepts any non-`0` first byte as true. Custom timings are retried safely, but a failing mode switch can still leave display hardware in an intermediate state. Cleanup must stay aligned with probe labels because resources are a mix of fbdev, sysfs, I/O port, LFB memory, MTRR, modelist, and helper allocations.

## Test/build signals
Build coverage requires `CONFIG_FB_UVESA` and connector support, with x86-specific palette/panning code compiled only on matching architectures. Runtime success signals include `v86d` startup or existing listener, VBE info reporting, nonempty `vbe_modes`, successful LFB mapping and framebuffer registration, sane sysfs attributes, working `fbset` mode changes, palette updates in 8bpp modes, blank/unblank behavior, and clean module unload that sends `TF_EXIT` if the helper was started.
