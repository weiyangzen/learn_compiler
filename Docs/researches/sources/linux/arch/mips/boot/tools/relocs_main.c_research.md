# Research: sources/linux/arch/mips/boot/tools/relocs_main.c

## Purpose
Command-line front-end for the `relocs` host utility.

## Important APIs/Data Structures
- Key functions: `die()`, `usage()`, `main()`

## Control Flow
`main()` parses mode flags, opens the input ELF file, reads `EI_CLASS`, and dispatches to `process_32()` or `process_64()`. Error reporting is centralized through `die()` and `usage()`.

## Dependencies
- Headers: `<stdio.h>`, `<stdint.h>`, `<stdarg.h>`, `<stdlib.h>`, `<string.h>`, `<errno.h>`, `<endian.h>`, `<elf.h>`, `"relocs.h"`
- Representative call dependencies: `die()` -> `va_start()`, `vfprintf()`, `va_end()`, `exit()`; `usage()` -> `die()`; `main()` -> `strcmp()`, `usage()`, `fopen()`, `die()`, `strerror()`, `fread()`

## Integration Points
Thin wrapper around the shared relocation engine in `relocs.c`.

## Risks
- As host-tool code, it must handle malformed binaries carefully or it can emit unusable boot artifacts.

## Test/Build Signals
- Host-tool signal: the corresponding image-generation utility must build and run successfully on representative ELF inputs.
