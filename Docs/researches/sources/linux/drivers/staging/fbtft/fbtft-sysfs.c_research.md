# Research: sources/linux/drivers/staging/fbtft/fbtft-sysfs.c

## Purpose
`fbtft-sysfs.c` exposes runtime debug and gamma controls for FBTFT framebuffers. It parses textual gamma curves, expands shorthand debug levels, and creates/removes sysfs attributes on the framebuffer device.

## Important APIs/data structures
- Exports `fbtft_gamma_parse_str()`, `fbtft_expand_debug_value()`, `fbtft_sysfs_init()`, and `fbtft_sysfs_exit()` through `internal.h`.
- Uses `struct fbtft_par` for `debug`, `gamma.curves`, `gamma.lock`, and `fbtftops.set_gamma`.
- Provides `debug` and `gamma` device attributes with mode `0660`.

## Control flow
`fbtft_sysfs_init()` resolves the framebuffer device with `dev_of_fbinfo()`, creates `debug`, and creates `gamma` only when curves and a `set_gamma` callback exist. `store_debug()` parses a decimal debug value and expands low three-bit shorthand levels. `store_gamma_curve()` parses input into a temporary curve array, calls the panel `set_gamma()` operation, then copies it under the gamma mutex. `show_gamma_curve()` formats all curves as hex values.

## Dependencies
Depends on kernel string parsing (`strsep`, `strim`, `kstrtoul`), allocation, sysfs device attributes, framebuffer device helpers, mutexes, and FBTFT debug level definitions from `fbtft.h`.

## Integration points
`fbtft_register_framebuffer()` creates sysfs attributes after framebuffer registration, and `fbtft_unregister_framebuffer()` removes them. Panel drivers integrate by providing gamma metadata and a `set_gamma` callback.

## Risks
`sprintf_gamma()` repeatedly calls `scnprintf(&buf[len], PAGE_SIZE, ...)` with the full `PAGE_SIZE` rather than remaining space, so it relies on the bounded total gamma size to avoid overflow. Parser whitespace handling uses `strsep()` on spaces and can reject unexpected empty tokens. `device_create_file()` return values are ignored by init, so missing sysfs files may only appear as kernel warnings.

## Test/build signals
Runtime signals are readable/writable `debug` and optional `gamma` sysfs files, successful gamma updates on panels with `set_gamma`, and debug mask changes affecting FBTFT logs. Build signals are references from `fbtft-core.c` via `internal.h`.
