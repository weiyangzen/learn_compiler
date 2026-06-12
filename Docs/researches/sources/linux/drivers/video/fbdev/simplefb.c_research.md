# Research: sources/linux/drivers/video/fbdev/simplefb.c

## Purpose
`simplefb.c` implements the generic "simple-framebuffer" fbdev platform driver. It maps a preconfigured framebuffer left by firmware or a bootloader, exposes it through fbdev, and keeps any clocks, regulators, and power domains described by firmware enabled for the lifetime of the framebuffer.

## Important APIs/data structures
The driver registers platform driver `simple-framebuffer` with OF compatible string `"simple-framebuffer"`. The key entry points are `simplefb_probe()`, `simplefb_remove()`, `simplefb_destroy()`, `simplefb_parse_dt()`, `simplefb_parse_pd()`, and `simplefb_setcolreg()`. `struct simplefb_params` stores parsed width, height, stride, format, and optional reserved-memory resource. `struct simplefb_par` stores the pseudo-palette, framebuffer physical base/size, optional reserved memory handle, and optional clock, regulator, and generic power-domain state. `simplefb_formats[]` is populated from `SIMPLEFB_FORMATS` and provides accepted pixel format descriptors.

## Control flow
Probe first honors the `simplefb` fb option disable path, then parses either platform data or device-tree properties `width`, `height`, `stride`, `format`, and optional `memory-region`. It selects the memory resource, tries to reserve it, allocates `fb_info`, fills fixed and variable screen information, maps the framebuffer with `ioremap_wc()`, gathers optional clocks/regulators/power domains, enables clocks and regulators, acquires the aperture to avoid conflicting framebuffer drivers, and registers the framebuffer. Remove simply unregisters the framebuffer; the fbdev destroy callback then disables regulators and clocks, detaches power domains, unmaps the framebuffer, releases `fb_info`, and releases any memory region this driver reserved.

## Dependencies
The file depends on fbdev core APIs, platform devices, OF parsing, reserved-memory conversion, aperture ownership, write-combined I/O mapping, common clock framework, regulator framework, and generic PM domains, with several helpers compiled as no-ops when the corresponding config symbols are absent. Platform-data support uses `struct simplefb_platform_data`; device-tree support uses a `simple-framebuffer` node and `SIMPLEFB_FORMATS` from the simplefb platform header.

## Integration points
It is built through `CONFIG_FB_SIMPLE` from the parent fbdev Makefile. Firmware or bootloader setup is the central integration point: this driver does not program display hardware, it preserves an already-active scanout buffer. Aperture acquisition coordinates handoff with native graphics drivers. Clock, regulator, and power-domain handling keeps display dependencies alive until the real hardware driver can take over or the simple framebuffer is removed.

## Risks
The driver trusts firmware-provided geometry, stride, format, and memory size; mismatches can expose a broken or unsafe framebuffer view. Failure to reserve the memory region is intentionally nonfatal, so overlap with unusual firmware regions is possible. Optional clock/regulator errors are mostly logged and ignored to preserve boot display, which can hide firmware/device-tree mismatches. Power-domain detach only actively unwinds multi-domain attachments; single-domain behavior is left to the driver core.

## Test/build signals
Build coverage is tied to `CONFIG_FB_SIMPLE` and optional OF/clock/regulator/PM-domain combinations. Runtime success is indicated by log lines reporting framebuffer address, format, mode, line length, and `fbN: simplefb registered!`. Negative signals include "Can't parse width/height/stride/format property", "Invalid format value", "No memory resource", "Unable to acquire aperture", and "Unable to register simplefb".
