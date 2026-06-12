# Research: sources/linux/scripts/make_fit.py

## Purpose
`make_fit.py` builds a Flattened Image Tree containing a kernel, optional ramdisk, and many DTBs, with optional compression, external data conversion, and composite DTB decomposition.

## Important APIs/Data Structures
The CLI requires architecture, OS, FIT name, output, kernel, and DTB inputs; options include compression, ramdisk, external FIT, decomposition, and verbose output. `COMP_TOOLS` maps compression names to extensions and executable fallbacks. FIT state is written through `libfdt.FdtSw`, and configuration entries are `(model, compatible, files)` records.

## Control Flow
`run_make_fit()` parses arguments, calls `build_fit()`, writes the FIT, optionally runs `mkimage -E -F`, then prints size statistics. `build_fit()` writes kernel and ramdisk image nodes, processes DTBs, emits configurations, packs the FDT, and returns bytes plus counts. DTB compression can run in a multiprocessing pool.

## Dependencies
It depends on Python 3, `libfdt`, compression tools such as `gzip` or `zstd`, and optionally `mkimage`. Decomposition depends on kernel `.dtb.cmd` files containing `scripts/dtc/fdtoverlay`.

## Integration Points
It integrates with Kbuild DTB lists, bootloaders that consume FIT images, and U-Boot `mkimage` for external data conversion.

## Risks
Composite DTB parsing depends on the exact `.cmd` command shape. Missing root `model` or `compatible` properties, absent compressors, or invalid DTBs fail the build. Compression subprocess failures are not deeply inspected beyond command availability.

## Test/Build Signals
Valid output is a written `.fit` file readable by libfdt or bootloader tooling. Verbose mode reports FIT size, optional header size, file count, and uncompressed size.
