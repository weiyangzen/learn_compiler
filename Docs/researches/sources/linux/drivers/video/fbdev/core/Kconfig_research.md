# Research: sources/linux/drivers/video/fbdev/core/Kconfig

## Purpose
This Kconfig file defines the selectable fbdev core features and helper libraries. It separates the core object, legacy `/dev/fb*` device support, DDC, cfb/sys drawing helpers, endian handling, deferred I/O, memory helper bundles, backlight linkage, mode helpers, and tile blitting.

## Important APIs and Data Structures
The important symbols are `FB_CORE`, `FB_DEVICE`, `FB_DDC`, `FB_CFB_*`, `FB_SYS_*`, `FB_*_REV_PIXELS_IN_BYTE`, `FB_DEFERRED_IO`, `FB_IOMEM_*`, `FB_SYSMEM_*`, `FB_DMAMEM_*`, `FB_BACKLIGHT`, `FB_MODE_HELPERS`, and `FB_TILEBLITTING`. Bundle symbols such as `FB_IOMEM_HELPERS` select the lower-level drawing and file-operation helpers needed by drivers.

## Control Flow
There is no runtime control flow. Configuration flow is expressed through `depends on` and `select`: enabling helper bundles pulls in fill/copy/imageblit and read/write support, deferred variants pull in `FB_DEFERRED_IO`, and `FB_DEVICE` gates legacy character-device, sysfs, and procfs interfaces.

## Dependencies
Most symbols depend on `FB` or `FB_CORE`. `FB_DDC` selects I2C and I2C bit-banging. `FB_DEVICE` defaults to `FB`, preserving legacy behavior unless explicitly disabled.

## Integration Points
The companion Makefile consumes these symbols to decide which objects enter `fb.o` or become standalone modules. Driver Kconfig entries elsewhere select these helpers according to memory type and operation requirements.

## Risks
Incorrect selections can build drivers without the helper symbols referenced by `fb_ops` macros. `FB_DEVICE=n` intentionally removes `/dev/fb*`, procfs, and sysfs interfaces but not framebuffer console support, which can surprise userspace-focused tests. Endianness reversal options affect packed low-bpp rendering semantics.

## Test and Build Signals
Build signals include successful `allyesconfig`/target configs with selected helper modules and no missing symbols for `cfb_*`, `sys_*`, `fb_io_*`, or `fb_sys_*`. Runtime signals depend on selected features: `/dev/fb*` availability for `FB_DEVICE`, deferred mmap writeback for `FB_DEFERRED_IO`, and DDC EDID probing when `FB_DDC` is enabled.
