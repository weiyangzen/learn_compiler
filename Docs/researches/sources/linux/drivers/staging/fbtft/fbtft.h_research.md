# Research: sources/linux/drivers/staging/fbtft/fbtft.h

## Purpose
`fbtft.h` is the public interface for the FBTFT staging subsystem. It defines display/platform/runtime data structures, operation callbacks, helper prototypes, driver registration macros, and debug bit definitions used by FBTFT core, bus, I/O, and panel drivers.

## Important APIs/data structures
- `struct fbtft_ops` defines transport, register, video-memory, reset, GPIO, backlight, variable, gamma, and display update callbacks.
- `struct fbtft_display` describes panel defaults such as dimensions, register width, bus width, bpp, fps, tx buffer size, init sequence, gamma shape, and default callbacks.
- `struct fbtft_platform_data` supplies per-device overrides including rotation, BGR, startbyte, gamma, and extra data.
- `struct fbtft_par` is the live runtime object embedded in `fb_info->par`.
- Registration macros `FBTFT_REGISTER_DRIVER()` and `FBTFT_REGISTER_SPI_DRIVER()` generate SPI/platform driver boilerplate.

## Control flow
Panel drivers populate `struct fbtft_display` and invoke one of the registration macros. The generated probe calls `fbtft_probe_common()`, which fills `struct fbtft_par` and its callback table. Runtime calls flow through `write_reg()` and `par->fbtftops` callbacks rather than direct transport calls.

## Dependencies
Includes Linux framebuffer, spinlock, SPI, and platform-device headers. Function prototypes reference FBTFT core, I/O, and bus helpers. Debug macros depend on `struct fbtft_par` carrying a device pointer and debug mask.

## Integration points
This header is the contract between individual panel drivers and the common FBTFT implementation. It also exposes exported helper symbols for modules and determines module init/exit wiring through its macros.

## Risks
The macro-generated driver code hides substantial behavior, so probe/remove errors can be harder to trace from a panel driver. `write_reg()` uses variadic arguments and assumes the callback interprets the argument count correctly. Many fields are public and mutable, which gives panel drivers flexibility but weakens invariants around bus width, buffers, GPIOs, and gamma state.

## Test/build signals
Compile-time signals include panel modules successfully expanding the registration macros and resolving prototypes. Runtime signals include generated SPI/platform drivers binding, `fbtft_probe_common()` being called, and debug masks producing messages through `fbtft_par_dbg*`.
