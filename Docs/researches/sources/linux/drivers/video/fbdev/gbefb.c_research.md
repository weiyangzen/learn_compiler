# Research: sources/linux/drivers/video/fbdev/gbefb.c

## Purpose
`gbefb.c` implements the SGI GBE framebuffer driver for SGI O2/IP32-style hardware. It allocates or maps framebuffer memory, builds a tile table so GBE's tiled DMA can present a mostly linear framebuffer to software, programs CRT or 1600SW flat-panel timings, handles colormap/gamma setup, supports mmap with per-tile remapping, and registers a platform fbdev device.

## Important APIs/Data Structures
`struct gbefb_par` stores the current variable mode, computed `struct gbe_timing_info`, a write-combine cookie, and validity state. Global state tracks the mapped GBE register block, framebuffer memory, DMA/physical addresses, tile table, revision, ypan/ywrap flags, pseudo-palette, hardware colormap cache, and monitor mode option.

Default CRT and LCD `fb_var_screeninfo` and `fb_videomode` structures provide fallback modes. `gbefb_ops` exposes check_var, set_par, setcolreg, blank, default drawing, and custom mmap.

## Control Flow
Probe parses options, reserves and maps the GBE MMIO region, reads revision, allocates a coherent tile table, maps preallocated boot memory or allocates write-combined framebuffer memory, records a write-combine mapping, fills the tile table with 64 KiB physical blocks, allocates a colormap, resets GBE, finds a requested/default mode, validates it, encodes fixed screeninfo, registers the framebuffer, and logs memory/revision.

`gbefb_check_var()` normalizes bpp to 8/16/32, rejects modes that cannot satisfy the linear-tile trick, computes PLL/timing, adjusts virtual dimensions, checks memory limits, and fills color bitfields. `gbefb_set_par()` turns off GBE, programs timing, mode registers, frame DMA tile table, tile geometry, gamma and color maps, then turns GBE back on.

Blanking turns DMA, pixel counter, and dot clock off for normal blank and reverses the sequence for unblank. `gbefb_mmap()` validates range and remaps each tile separately to userspace with architecture-specific framebuffer cache policy.

## Dependencies
The driver depends on platform devices, DMA mapping, MIPS cache/TLB behavior when built for MIPS, architecture write-combine helpers, fbdev, and GBE register definitions from `<video/gbe.h>`.

## Integration Points
On `CONFIG_SGI_IP32`, module init creates a matching platform device after registering the driver. fbcon/userspace use the registered framebuffer, sysfs exposes memory size and revision, and userspace mmap is translated through the tile table.

## Risks
The linear framebuffer illusion depends on mode dimensions producing a tile-compatible byte count; unsupported modes are rejected and comments call out problematic 800x600 8 bpp behavior. Global state limits the design to one device. Clock/DMA stop/start sequences rely on polling timeouts. Memory allocation for large framebuffer regions can fail on constrained systems unless boot memory was reserved.

## Test/Build Signals
Build coverage requires GBE/IP32 support and fbdev. Runtime signals include sysfs `size`/`revision`, successful MMIO reservation, tile-table allocation, visible CRT or 1600SW mode, correct palette/gamma, blank/unblank sequencing without timeout logs, working mmap across tile boundaries, and clean turn-off/remove.
