# Research: sources/linux/drivers/video/fbdev/via/accel.c

## Purpose
`accel.c` implements VIA Unichrome 2D acceleration setup and command submission helpers for framebuffer bitblt/fill operations, hardware cursor visibility, engine reset, virtual queue setup, and idle waiting.

## Important APIs/data structures
The exported functions are `viafb_setup_engine()`, `viafb_reset_engine()`, `viafb_show_hw_cursor()`, and `viafb_wait_engine_idle()`. Internally, `viafb_set_bpp()` programs engine bpp mode, while `hw_bitblt_1()` and `hw_bitblt_2()` implement two register layouts selected by chip generation. The functions use `struct viafb_par`, its shared `chip_info`, `vdev->engine_mmio`, `cursor_vram_addr`, `vq_vram_addr`, and the register/bit constants from `accel.h`.

## Control flow
Engine setup obtains the MMIO base, selects `hw_bitblt_1` for older H2/H5-style chips and `hw_bitblt_2` for VX800/VX855/VX900 M1 chips, reserves framebuffer memory from the top for the hardware cursor and virtual queue, optionally reserves camera framebuffer memory, and calls reset.

Each bitblt helper validates operation kind, fill ROP, bpp, coordinate/address/pitch hardware field limits, handles overlapping framebuffer copies by reversing direction bits, writes engine registers, starts the command, and streams source data to the MMIO blit window for system-memory sources. Reset clears engine registers, initializes AGP/transport registers, programs virtual queue bounds, and initializes cursor registers. Idle waiting polls generation-specific busy bits until clear or `MAXLOOP`.

## Dependencies
The file depends on VIA core MMIO mappings, fbdev `struct fb_info`, `struct viafb_par` from the wider driver, chip identifiers from `chip.h`, acceleration constants from `accel.h`, and optional camera support under `CONFIG_VIDEO_VIA_CAMERA`.

## Integration points
`viafb_setup_engine()` is called during VIA framebuffer initialization to install the shared hardware bitblt callback used by higher-level fbdev drawing paths. `viafb_wait_engine_idle()` is a synchronization primitive before operations that require the 2D engine to quiesce. Cursor memory reservation coordinates with the cursor drawing and display code elsewhere in the driver.

## Risks
The helpers perform many hardware field-limit checks but assume `width` and `height` are nonzero before subtracting one. Memory reservation for cursor/VQ/camera subtracts from `fbmem_free` without local bounds checks. If the engine never becomes idle, polling burns until `MAXLOOP` and logs an error without resetting. The two bitblt register layouts are similar but not identical; future chip additions must choose the correct callback and busy masks.

## Test/build signals
Build signals require `CONFIG_FB_VIA` and successful linkage with `viafbdev` shared structures. Runtime signals include non-null `engine_mmio`, selected `hw_bitblt` callback for known chips, successful cursor/VQ allocation, engine reset without hangs, correct accelerated fills/copies for 8/16/32 bpp, and no `viafb_wait_engine_idle: not syncing` messages under normal drawing load.
