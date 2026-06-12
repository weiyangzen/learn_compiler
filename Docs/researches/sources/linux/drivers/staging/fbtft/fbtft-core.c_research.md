# Research: sources/linux/drivers/staging/fbtft/fbtft-core.c

## Purpose
`fbtft-core.c` is the central framebuffer glue for small TFT LCD modules. It allocates `fb_info`, installs default FBTFT operations, handles dirty-line deferred I/O, initializes displays from static sequences or firmware properties, registers framebuffer/sysfs/backlight support, and provides the common SPI/platform probe and remove helpers used by panel drivers.

## Important APIs/data structures
- Exports `fbtft_write_buf_dc()`, `fbtft_dbg_hex()`, `fbtft_framebuffer_alloc()`, `fbtft_framebuffer_release()`, `fbtft_register_framebuffer()`, `fbtft_unregister_framebuffer()`, `fbtft_init_display()`, `fbtft_probe_common()`, and `fbtft_remove_common()`.
- Uses `struct fbtft_par` as runtime state: framebuffer, transport handles, GPIO descriptors, dirty-line markers, gamma data, debug flags, and callback table.
- Uses `struct fbtft_display` and `struct fbtft_platform_data` to combine driver defaults, platform data, and firmware properties.
- Installs `struct fb_ops fbtft_ops` via `FB_GEN_DEFAULT_DEFERRED_SYSMEM_OPS()` and deferred I/O callbacks.

## Control flow
Probe enters `fbtft_probe_common()`, obtains platform data or firmware properties, calls `fbtft_framebuffer_alloc()`, selects register/video-memory/write callbacks based on bus and register width, handles 9-bit SPI setup or emulation, then calls `fbtft_register_framebuffer()`. Registration requests GPIOs, verifies required pins, initializes the display, applies variables/gamma, registers backlight, registers the framebuffer, creates sysfs files, and turns on backlight. Screen writes mark dirty ranges through fb damage hooks; deferred I/O merges page refs and calls `update_display()`, which sets the address window and writes the relevant video memory span.

## Dependencies
Depends on Linux framebuffer, deferred I/O, SPI, platform device, GPIO descriptor, backlight, firmware property, MIPI DCS, timing, memory allocation, and locking APIs. It depends on `fbtft.h` for public structures/macros and `internal.h` for sysfs/gamma helpers. It calls bus helpers declared in `fbtft.h` and implemented outside this file.

## Integration points
Panel drivers integrate through the FBTFT registration macros and callback table. Device tree or other firmware properties supply `width`, `height`, `regwidth`, `buswidth`, `init`, GPIOs, `rotate`, `bgr`, `fps`, `txbuflen`, and `gamma`. Userspace integrates through `/dev/fb*`, framebuffer sysfs, backlight devices, and the optional `debug`/`gamma` sysfs attributes.

## Risks
The init-sequence writers pass a fixed 64-argument list even when fewer values are valid, so correctness depends on the callback consuming only the supplied length. `display` fields are mutated by platform overrides, which can surprise shared static display descriptions. Error cleanup after registration failures unregisters backlight but does not undo all side effects such as GPIO requests because GPIOs are devm-managed. Dirty-line bounds are sanity-checked but depend on line length and yres being initialized consistently.

## Test/build signals
Build coverage comes from FBTFT panel modules that call `fbtft_probe_common()` and link against the exported symbols. Runtime signals include successful framebuffer registration, the `fb_dbg()` registration line, sysfs `debug`/`gamma` files, backlight state changes, and optional display update timing logs via debug flags.
