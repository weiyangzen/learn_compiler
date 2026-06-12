# Research: sources/linux/drivers/video/logo/pnmtologo.c

## Purpose
This host utility converts ASCII PNM logo images into C source defining Linux boot logo data. It supports monochrome PBM, 16-color VGA PPM, 224-color CLUT PPM, and 256-level grayscale PGM output formats.

## Important APIs/Data Structures
Global state tracks program/input/output names, selected logo name/type, image dimensions, pixel matrix, CLUT array, and output stream. `struct color` stores RGB bytes. Core functions are `read_image()`, `write_header()`, `write_footer()`, `write_logo_mono()`, `write_logo_vga16()`, `write_logo_clut224()`, `write_logo_gray256()`, `die()`, `usage()`, and `main()`.

## Control Flow
`main()` parses `-h`, `-n`, `-o`, and `-t`, requires one input filename, reads the image, then dispatches to the selected writer. `read_image()` accepts only ASCII P1/P2/P3 formats, rejects binary P4/P5/P6, parses width/height/maxval, allocates a row array, and normalizes samples to 0-255. Writers validate format-specific constraints, emit a generated-file header, encode pixel data as hex bytes, optionally emit a CLUT table, and finally emit `const struct linux_logo`.

## Dependencies
The tool depends on libc, POSIX `getopt`, ASCII PNM input conventions, and the kernel `linux_logo.h` structure layout. It is built as a kbuild host program by the local Makefile.

## Integration Points
The logo Makefile invokes it to generate `logo_linux_*.c` and other `*_clut224.c` files from configured logo assets. Generated symbol names are derived from output filenames or `-n`.

## Risks
Memory allocated for image rows is not freed before process exit, which is acceptable for a short-lived host tool. PBM parsing has special handling for broken files without whitespace between digits. CLUT224 generation fails after 224 unique colors, so input assets must be quantized first. Binary PNM files are deliberately unsupported.

## Test/Build Signals
Build signals are host compilation through `hostprogs`. Tests should cover P1/P2/P3 parsing, comment handling, each `-t` mode, invalid colors for mono/VGA16/gray, CLUT overflow, output-to-file, and generated C compilation.
