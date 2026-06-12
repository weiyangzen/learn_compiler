# Research: sources/linux/drivers/video/fbdev/pmag-aa-fb.c

## Purpose
`pmag-aa-fb.c` supports the DEC PMAG-AA TurboChannel monochrome framebuffer. It maps Bt455 RAMDAC registers, Bt431 cursor registers, and framebuffer memory, initializes monochrome color/cursor hardware, and registers a fixed 1280x1024 fbdev device.

## Important APIs/Data Structures
- `struct aafb_par` stores the MMIO base plus typed Bt455 and Bt431 register mappings.
- `aafb_defined` describes the fixed 1280x1024 visible mode with 2048-pixel virtual line width, 8 bpp storage, grayscale semantics, sync timings, and sync-on-green.
- `aafb_fix` describes a packed-pixel `FB_VISUAL_MONO10` framebuffer with 2048-byte lines and 2 MiB memory.
- `aafb_ops` uses default I/O-memory fbdev operations plus custom blank and cursor callbacks.
- Cursor operations delegate shape, position, erase, enable, and initialization to Bt431 helpers; color updates use Bt455 helper writes.

## Control Flow
- Module init checks built-in fb options and registers a TurboChannel driver matching `DEC`/`PMAG-AA`.
- Probe allocates `fb_info`, installs fixed/variable screen info, reserves the whole TC slot memory region, maps MMIO between Bt455 and framebuffer offsets, derives Bt455/Bt431 pointers, maps framebuffer memory, initializes two monochrome colormap entries, erases and initializes the hardware cursor, registers fbdev, takes a device reference, and logs the fb node.
- `aafb_cursor()` rejects oversize cursors, handles disable/enable, applies position, updates overlay colors, and programs cursor shape/image/mask according to fbdev cursor flags.
- `aafb_blank()` changes the foreground colormap entry to black or white to blank/unblank.
- Remove unregisters fbdev, unmaps framebuffer and MMIO, releases the TC resource, drops the device reference, and frees `fb_info`.

## Dependencies
- Linux TurboChannel bus, fbdev, I/O memory, module, timer, and kernel APIs.
- Local Brooktree helper headers `bt455.h` and `bt431.h`.
- The driver assumes PMAG-AA slot-relative offsets for DAC, cursor, and framebuffer memory.

## Integration Points
- Registers a `tc_driver` named `pmagaafb` on `tc_bus_type`.
- Exposes standard fbdev memory operations and cursor callback to console/userspace.
- Uses Bt455/Bt431 helper APIs shared with other DEC framebuffer support.

## Risks
- The framebuffer uses 8-bit storage but only the least significant bit is semantically used; userspace assuming full 8-bit color will not get color output.
- Cursor color programming maps any nonzero fg/bg index to `0xf`, so rich cursor palettes are not supported.
- Resource mapping uses pointer arithmetic from a partial MMIO mapping; offset constants must stay consistent with the mapped range.
- Blanking by colormap write does not disable video timings or sync.

## Test/Build Signals
- Build requires TurboChannel support and the Bt455/Bt431 helper headers.
- Runtime probe should log `PMAG-AA` fb registration at the TC device name.
- Functional checks should cover framebuffer mmap/write, monochrome colormap blank/unblank, cursor size rejection, cursor positioning, and remove cleanup.
