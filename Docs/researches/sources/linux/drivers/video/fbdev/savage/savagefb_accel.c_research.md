# Research: sources/linux/drivers/video/fbdev/savage/savagefb_accel.c

## Purpose
`savagefb_accel.c` implements optional 2D hardware acceleration callbacks for the Savage framebuffer driver. It accelerates fbdev sync, copyarea, fillrect, and 1-bpp image blits by emitting BCI rectangle commands into the Savage command buffer.

## Important APIs and Data Structures
- `savagefb_rop[]` maps fbdev raster operations to Savage BCI ROP codes for copy and XOR.
- `savagefb_sync()` waits for engine idle through `par->SavageWaitIdle`.
- `savagefb_copyarea()` emits source/destination rectangle copy commands with direction flags adjusted for overlap.
- `savagefb_fillrect()` emits solid-fill rectangle commands, resolving pseudocolor versus truecolor palette values.
- `savagefb_imageblit()` accelerates 1-bpp monochrome image blits and falls back to `cfb_imageblit()` for other depths.
- BCI command construction uses macros and `struct savagefb_par` fields from `savagefb.h`.

## Control Flow
- The main driver installs these callbacks in `savagefb_ops` only when `CONFIG_FB_SAVAGE_ACCEL` is enabled.
- Each operation rejects zero-area requests, resets `par->bci_ptr`, constructs a command word, waits for enough FIFO space through `SavageWaitFifo`, and writes command/data dwords with `BCI_SEND()`.
- Copy direction is selected from relative source/destination coordinates to avoid corrupting overlapping copies.
- Monochrome image blit rounds source width to a 32-pixel boundary, computes dword payload size, sends foreground/background colors, destination rectangle, and bitmap data.

## Dependencies
- Depends on the main driver having initialized MMIO, BCI base, command buffer pointer, and wait callbacks.
- Uses fbdev drawing structures and fallback `cfb_imageblit()` for unsupported image depths.
- Built only when the Makefile includes it through `CONFIG_FB_SAVAGE_ACCEL`.

## Integration Points
- Provides symbols declared in `savagefb.h` and referenced by `savagefb_driver.c`.
- Works with fbcon and userspace framebuffer drawing through fbdev acceleration hooks.
- Shares pseudo-palette and visual interpretation with mode-setting and colormap code in the main driver.

## Risks
- FIFO space calculation for image blits depends on computed payload size; bad image metadata could overrun command expectations.
- `rect->rop` indexes a two-entry array; fbdev is expected to pass supported ROP values, but unchecked unexpected values would be unsafe.
- Hardware clipping coordinates are constrained elsewhere in the main driver; acceleration assumes those limits are already enforced.
- No locking is visible in these callbacks, so serialization relies on fbdev/core call context and hardware wait functions.

## Test and Build Signals
- Build requires `CONFIG_FB_SAVAGE_ACCEL`.
- Runtime validation should include fbcon scrolling, rectangle fills, overlapping copies in both directions, monochrome font rendering, truecolor and pseudocolor fills, and `fb_sync`.
- Disabling acceleration should still build and use generic cfb drawing operations from the main driver.
