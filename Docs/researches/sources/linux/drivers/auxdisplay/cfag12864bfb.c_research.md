# Research: sources/linux/drivers/auxdisplay/cfag12864bfb.c

## Purpose
Wraps the exported CFAG12864B shadow buffer in a Linux framebuffer device so userspace can draw into the LCD via standard `fbdev` interfaces and direct mmap.

## Important APIs/data structures
- `cfag12864bfb_fix` and `cfag12864bfb_var`: static framebuffer geometry descriptors for the 128x64 monochrome display.
- `cfag12864bfb_mmap()`: maps the single backing page containing `cfag12864b_buffer`.
- `cfag12864bfb_probe()` and `cfag12864bfb_remove()`: platform driver callbacks.
- `cfag12864bfb_driver` plus the synthetic `cfag12864bfb_device`: self-contained platform-device registration for this simple fb wrapper.

## Control flow
- Module init first checks `cfag12864b_isinited()`, then calls `cfag12864b_enable()` to start panel refresh.
- It registers the platform driver, allocates a matching platform device, and relies on probe to allocate/register the framebuffer.
- Probe fills `struct fb_info` with static geometry, points `screen_buffer` at `cfag12864b_buffer`, and registers the framebuffer.
- Exit unregisters the platform device/driver and disables CFAG12864B refresh.

## Dependencies
- Directly depends on the exported CFAG12864B symbols from `<linux/cfag12864b.h>`.
- Uses the framebuffer core (`framebuffer_alloc()`, `register_framebuffer()`, `vm_map_pages_zero()`).
- Uses the platform bus only as a convenient wrapper; no firmware-described hardware exists here.

## Integration points
- Couples framebuffer userspace access to the lower-level refresh engine implemented in `cfag12864b.c`.
- Exposes `/dev/fb*` semantics for a device that is otherwise only available through in-kernel exports.

## Risks
- The driver assumes exclusive ownership of CFAG12864B refresh by failing if `cfag12864b_enable()` reports the device is already in use.
- `fb_info` has no acceleration or damage tracking; all optimization is delegated to `cfag12864b.c`.
- The synthetic platform-device pattern is simple but unusual, so ordering bugs appear if the underlying driver is not loaded first.

## Test/build signals
- Successful init requires `cfag12864b` to already be initialized, otherwise it logs an explicit error and returns.
- `fb_mmap` support is a useful runtime signal because it proves the exported page is present and mappable.
- Build signals are implicit through inclusion of framebuffer and platform infrastructure; runtime registration prints the framebuffer device name.
