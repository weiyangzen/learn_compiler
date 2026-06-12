# Research: sources/linux/scripts/dtc/util.c

## Purpose
`util.c` provides common dtc/libfdt utility behavior: allocation-backed string helpers, path joining, printable-string detection, escape parsing, device-tree blob file I/O, type-format decoding, human-readable data printing, version output, and standardized usage output.

## Important APIs/data structures
- `xstrdup()`, `xstrndup()`, `xasprintf()`, and append variants use fatal allocation wrappers from `util.h`.
- `utilfdt_read_err()`/`utilfdt_write_err()` are errno-returning blob I/O helpers; `utilfdt_read()`/`utilfdt_write()` add stderr messages.
- `utilfdt_decode_type()` parses dtc utility format strings.
- `utilfdt_print_data()` prints strings, 32-bit cells, or raw bytes.
- `util_usage()` and `util_version()` terminate after printing CLI metadata.

## Control flow
Most helpers are direct transformations. File reading opens a path or stdin, grows a buffer until `read()` returns zero, then returns the buffer or errno. Writing computes blob size through `fdt_totalsize()` and writes until complete. Escape parsing dispatches one-character C escapes plus octal and hex cases. Usage formatting pre-scans long-option lengths before printing aligned help.

## Dependencies
The file depends on libc, POSIX `open/read/write/close`, `libfdt.h`, `util.h`, and `version_gen.h`. It uses endian-safe libfdt conversion for printed cells.

## Integration points
The helpers are shared by dtc applets such as `dtc`, `fdtget`, `fdtput`, and overlay tooling. The common usage macros in `util.h` rely on `util_usage()` here.

## Risks
`utilfdt_read_err()` stores allocated capacity in `len`, not the final byte count, which callers must understand. Hex escape parsing dies on `\x` without digits. I/O helpers close stdin when reading `-`, which is intentional here but relevant if embedded in larger processes.

## Test/build signals
Signals include host builds of dtc utilities, tests for printable strings and escaped DTS strings, read/write round trips through libfdt blobs, and CLI help/version output checks.
