# Research: sources/linux/drivers/video/fbdev/valkyriefb.c

## Purpose
`valkyriefb.c` is the fbdev driver for Apple Valkyrie display hardware on supported PowerMac and 68k Macintosh systems. It maps the framebuffer, colormap registers, and Valkyrie control registers, chooses a monitor mode from options, NVRAM, or monitor sense, and exposes a packed-pixel framebuffer with 8-bit pseudocolor or 16-bit directcolor operation.

## Important APIs/data structures
`struct fb_info_valkyrie` embeds `struct fb_info`, driver mode parameters, mapped register pointers, physical addresses, monitor sense value, total VRAM, and a 16-entry pseudo palette. `struct fb_par_valkyrie` stores the selected Mac `vmode`, `cmode`, visible and virtual sizes, and the `struct valkyrie_regvals` timing entry from `valkyriefb.h`.

The fbdev surface is `valkyriefb_ops`: `fb_check_var`, `fb_set_par`, `fb_setcolreg`, and `fb_blank`, plus default I/O-memory operations. Internal helpers convert between fbdev variables and Mac mode IDs, compute VRAM requirements, set clock bytes through CUDA when available, read monitor sense pins, and initialize `fix`/`info`.

## Control flow
Module init parses `video=valkyriefb:` options, rejects unsupported machines, discovers the framebuffer/control-register physical addresses either from hardcoded m68k Macintosh values or Open Firmware, allocates the combined info structure, reserves and maps memory, chooses a mode, initializes `fb_info`/`fix`, programs the hardware mode, allocates the colormap, and registers the framebuffer.

Mode selection reads monitor sense, optionally reads PowerMac NVRAM `NV_VMODE` and `NV_CMODE`, falls back through `mac_map_monitor_sense()`, and downgrades color depth when the selected mode lacks pitch data or exceeds 1 MiB VRAM. `valkyriefb_set_par()` converts the current `var` to mode parameters, resets Valkyrie, writes mode/depth registers, programs the clock bytes, and enables display output. `setcolreg` writes three DAC bytes through the colormap register pair and updates the pseudo palette for 16-bit entries.

## Dependencies
The file depends on fbdev core, `macmodes.h` mode conversion helpers, the Valkyrie register/timing definitions in `valkyriefb.h`, Open Firmware address APIs on PowerMac, classic Macintosh machine data under `CONFIG_MAC`, NVRAM support when reachable, and CUDA/ADB for clock programming under `CONFIG_ADB_CUDA`.

## Integration points
It is initialized through `module_init()` rather than a platform or OF driver registration. It integrates with Apple-specific boot firmware data and monitor-sense conventions, while exposing a normal fbdev device to fbcon and userspace. The mode tables in `valkyriefb.h` are the hardware contract for supported resolutions and pitches.

## Risks
The driver has minimal cleanup after successful registration and no remove path, matching older built-in framebuffer style but making hot-unload behavior limited. Address discovery is platform-specific and hardcoded on m68k. Mode validation rejects panning, wrapping, and virtual resolutions beyond the visible mode. Clock programming is conditional; without CUDA support, the clock helper becomes a no-op. The source contains duplicated `while (!req.complete)` text in `set_valkyrie_clock()`, which is suspicious even if compiled as nested equivalent polling.

## Test/build signals
Build coverage depends on Apple fbdev configurations with `macmodes.h` available. Runtime signals include successful monitor sense logging, selected mode/cmode logging, mapped framebuffer/control registers, `valkyrie frame buffer device` registration, correct palette changes in 8bpp, and blanking behavior through mode register writes. Mode-switch tests should verify rejection of unsupported cmodes, unsupported vmode table entries, and VRAM-overflowing configurations.
