# Research: sources/linux/arch/s390/kernel/vdso/gen_vdso_offsets.sh

## Purpose
- Converts `nm` output for the built s390 vDSO ELF into preprocessor `#define` lines containing offsets of exported `__kernel_*` symbols.

## Important APIs and Data Structures
- The script’s single `sed` expression matches lines of the form `<hex> . __kernel_<name>` and emits `#define vdso_offset_<name>\t0x<hex>`.

## Control Flow
- Reads `nm` output on stdin, filters only matching exported vDSO symbols, and prints header-ready macro definitions to stdout.
- The Makefile sorts the result and writes it to `include/generated/vdso-offsets.h`.

## Dependencies
- Relies on stable `nm` output format for the relevant symbol class and names.
- Used only from the vDSO Makefile pipeline.

## Integration Points
- Feeds generated offsets into kernel code that needs to find specific vDSO entry points inside the embedded shared object.

## Risks
- Any change in symbol naming or `nm` output format would silently drop macros or generate wrong names.
- The script intentionally stays minimal because embedding the transformation in Make syntax caused rebuild instability.

## Test/Build Signals
- Build success is visible in a populated `include/generated/vdso-offsets.h` containing the expected `vdso_offset_*` macros.
