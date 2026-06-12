# Research: sources/linux/scripts/dtc/fdtoverlay.c

## Purpose
`fdtoverlay` applies one or more overlay DTB files to a base DTB and writes the resulting packed blob. It is a libfdt command-line frontend for overlay application.

## Important APIs/Data Structures
`BUF_INCREMENT` controls retry growth on insufficient space. `apply_one()` applies a single overlay to a copy of the base. `do_fdtoverlay()` reads all blobs, applies overlays in order, packs the result, and writes output. Global `verbose` controls input/output reporting.

## Control Flow
`main()` parses common options plus `-i`, `-o`, and `-v`, validates input/output and overlay arguments, optionally prints names, and calls `do_fdtoverlay()`. Each overlay application copies base and overlay buffers, retries `fdt_open_into()` with larger buffers when `fdt_overlay_apply()` returns `FDT_ERR_NOSPACE`, and reports missing `__symbols__` guidance on failure.

## Dependencies
It depends on libfdt overlay APIs, local `util.h` read/write/allocation helpers, `getopt`, and standard C library headers.

## Integration Points
The Makefile builds this host utility when `CONFIG_DTC` is enabled. It complements `dtc -@` output: base blobs generally need a `/__symbols__` node for symbolic overlays.

## Risks
Failed overlay application can corrupt input buffers, so the code copies both base and overlay before applying. Buffer growth is linear by 64 KiB and may loop several times for large overlays. Error cleanup must free base and overlay blobs correctly.

## Test/Build Signals
Signals are a writable output DTB with overlays applied in argument order, verbose filename output, and clear libfdt errors on invalid overlays. Tests should cover missing symbols, multiple overlays, insufficient initial space, incomplete blobs, and write failures.
