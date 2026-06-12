# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/omapfb.h

## Purpose
`omapfb.h` is the private shared header for the OMAP2/3 framebuffer driver. It defines driver state structures, debug helpers, shared prototypes, and small inline helpers used by the OMAP main, sysfs, ioctl, and memory/overlay code.

## Important APIs/Data Structures
- `DBG()` is compiled to conditional debug printing when `CONFIG_FB_OMAP2_DEBUG_SUPPORT` enables `DEBUG`; otherwise it compiles to `no_printk`.
- `FB2OFB(fb_info)` converts an fbdev `struct fb_info` to appended `struct omapfb_info`.
- `OMAPFB_MAX_OVL_PER_FB` limits direct overlays per framebuffer to three.
- `struct omapfb2_mem_region` tracks per-fb memory attributes, DMA token/handle, physical and virtual addresses, VRFB state, size, type, allocation/mapping flags, mmap count, lock, and lock reference count.
- `struct omapfb_info` stores per-fb ID, memory region, attached overlays, parent device, rotation type, per-overlay rotations, and mirror flag.
- `struct omapfb_display_data` stores per-display DSS device, bpp override, update mode, auto-update state, and delayed work.
- `struct omapfb2_device` is the top-level device state with fb arrays, display/overlay/manager arrays, pseudo palette, mutex, and auto-update workqueue.
- `struct omapfb_colormode` binds DSS color modes to fbdev bpp/nonstd/bitfield descriptions.

## Control Flow
- Inline helpers provide common control edges rather than standalone flow: `fb2display()` returns the display connected to the first overlay of a framebuffer, `get_display_data()` locates a display state entry, `omapfb_lock()`/`omapfb_unlock()` serialize top-level driver mutations, and `omapfb_overlay_enable()` dispatches to overlay enable/disable.
- `omapfb_get_mem_region()` takes a nested read lock on a memory region and increments `lock_count`; `omapfb_put_mem_region()` reverses that. Other code asserts this reference before validating or programming memory-backed state.

## Dependencies
- Linux rwsem and DMA mapping APIs.
- OMAP fb/DSS public types from `<video/omapfb_dss.h>`.
- External modules in the same driver family implement the declared prototypes, including main driver, sysfs, and ioctl code.

## Integration Points
- Included by `omapfb-main.c` and `omapfb-sysfs.c`, and intended for the driver's ioctl implementation.
- It is the contract between framebuffer objects, memory regions, sysfs mutation, VRFB setup, and DSS overlay programming.
- The `omapfb2_device` arrays are populated from DSS enumeration in the platform probe and consumed throughout the driver.

## Risks
- `get_display_data()` calls `BUG()` if the display is not found, so callers rely on probe-time invariants and correct DSS object lifetimes.
- `fb2display()` returns the display for only the first attached overlay, which can be ambiguous for fbs with multiple overlays.
- Nested region locking uses `rg->id` as the lock subclass; incorrect IDs or shared regions could make lockdep signals harder to interpret.
- Fixed-size arrays in `omapfb2_device` constrain scalability and require probe code to avoid overrun.

## Test/Build Signals
- Header build signals come from compiling all OMAP fbdev translation units that include it.
- Locking-sensitive runtime signals include absence of `WARN_ON(!atomic_read(&region->lock_count))` in main driver paths and no lockdep reports under sysfs/mmap/mode changes.
- Multi-overlay and multi-display configurations should be used to validate the assumptions encoded in `fb2display()` and `get_display_data()`.
