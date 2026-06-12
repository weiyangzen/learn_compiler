# Research: sources/linux/drivers/video/fbdev/pvr2fb.c

## Purpose
`pvr2fb.c` is an fbdev driver for NEC PowerVR2 graphics hardware, primarily Sega Dreamcast PVR2 and optionally PCI NEC Neon250. It translates framebuffer modes into PVR2 display-window registers, handles cable/output selection, supports palette/pseudo-palette programming, and optionally accelerates writes through SH DMA.

## Important APIs/Data Structures
- `struct pvr2fb_par` stores current display timing, border/window positions, frame start address, interlace/doublescan/lowres flags, MMIO base, and a 16-entry pseudo-palette.
- `pvr2_fix` and `pvr2_var` define fixed and default variable fbdev properties.
- `pvr2_modedb[]` provides NTSC and VGA startup modes.
- `cables[]` and `outputs[]` map string parameters to cable/output enums.
- `pvr2fb_ops` supplies fbdev read/write, draw, mmap, color register, blank, check-var, and set-par callbacks.
- Board-specific initialization is abstracted by `struct pvr2_board` entries for Dreamcast and PCI builds.

## Control Flow
- `pvr2fb_init()` rejects disabled modesetting, parses boot options when built-in, allocates one global `fb_info`, and tries each configured board initializer.
- Dreamcast init validates `mach_is_dreamcast()`, detects cable type, chooses monitor limits/video output, fills physical VRAM/MMIO ranges, requests the vblank IRQ, optionally requests DMA, then calls `pvr2fb_common_init()`.
- PCI init removes conflicting apertures, enables the PCI device, requests BAR regions, fills VRAM/MMIO from BAR0/BAR1, and calls common initialization.
- `pvr2fb_common_init()` maps VRAM/MMIO, clears VRAM, sets fbops/fix/par/palette state, finds a mode, allocates cmap, registers the framebuffer, initializes display registers, and optionally creates an SH store-queue mapping.
- `pvr2fb_check_var()` normalizes bpp, panning/wrapping, interlace/doublescan and broadcast flags, validates PAL/NTSC horizontal totals, and checks VRAM capacity.
- `pvr2fb_set_par()` detects cable state, computes border/window timing and `line_length`, and stores the display start address. Actual hardware updates happen on vblank through flags.
- `pvr2fb_interrupt()` applies pending pan/full-mode updates and blanking during vblank by calling `pvr2_update_display()`, `pvr2_init_display()`, and `pvr2_do_blank()`.
- `pvr2fb_exit()` calls all board exits, unmaps store queues, unregisters fbdev, and releases the framebuffer.

## Dependencies
- Linux fbdev core, PCI, aperture helpers, I/O remapping, and optional DMA/page pinning APIs.
- Dreamcast-specific headers for machine detection, system ASIC vblank IRQ, and cable GPIO registers under `CONFIG_SH_DREAMCAST`.
- SH store queue API under `CONFIG_SH_STORE_QUEUES`.
- SH/PVR2 DMA APIs under `CONFIG_PVR2_DMA`.

## Integration Points
- Exposes a global fbdev device registered by `register_framebuffer()`.
- Can bind either through Dreamcast platform-style init or PCI driver registration.
- Uses `fb_get_options("pvr2fb", ...)` for built-in command-line options including `inverse`, `cable:`, `output:`, `nopan`, `nowrap`, and mode strings.
- Uses vblank IRQ on Dreamcast for synchronized register changes.
- Optionally remaps VRAM with the SH store queue API and uses DMA-backed `.fb_write`.

## Risks
- The driver relies on global `fb_info` and `currentpar`, so only one active device is supported cleanly.
- Several timing formulas and comments mark PAL/NTSC border values and low-resolution modes as uncertain or broken.
- `pvr2fb_set_par()` computes `disp_start` using `(line_length * yoffset) * line_length`, which is a notable offset-risk area when reviewing behavior.
- Vblank-synchronized flags are global and not protected by strong locking.
- Optional DMA write code pins user pages and does a crude contiguity check; boundary and partial-page behavior needs scrutiny.
- PCI remove unmaps and releases regions but shared common cleanup is performed later by module exit.

## Test/Build Signals
- Build matrix should cover `CONFIG_SH_DREAMCAST`, `CONFIG_PCI`, `CONFIG_PVR2_DMA`, and `CONFIG_SH_STORE_QUEUES`.
- Compile signals include correct fb helper macro expansion and availability of Dreamcast/SH-specific headers.
- Runtime success is indicated by common-init info logs showing revision, memory use, mode, cable, and output.
- Functional checks include mode validation failures for wrong pixclock or PAL/NTSC totals, vblank-driven pan/blank updates, cmap/pseudo-palette changes at 16/24/32 bpp, PCI probe/remove, and Dreamcast IRQ/DMA allocation failures.
