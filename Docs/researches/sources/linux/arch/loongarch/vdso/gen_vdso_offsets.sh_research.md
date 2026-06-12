# Research: sources/linux/arch/loongarch/vdso/gen_vdso_offsets.sh

## Purpose
This script converts `nm` output for the built LoongArch vDSO into a generated header of symbol offsets for symbols named `VDSO_*`.

## Important APIs/data structures
- `sed` expression that rewrites matching lines into `#define vdso_offset_<symbol>\t0x<addr>`.

## Control flow
- The script reads symbol-table text from stdin.
- It normalizes leading zero formatting and filters only lines matching the pattern for global data/text symbols named `VDSO_<name>`.
- Matching lines are emitted as C preprocessor `#define` constants.

## Dependencies
- POSIX shell and `sed`.
- Upstream build step that pipes `nm` output into this script.

## Integration points
- Invoked by the vDSO Makefile to create `include/generated/vdso-offsets.h`.
- Kernel-side code can then use stable symbol offsets into the embedded vDSO image.

## Risks
- The regex depends on `nm` output format and symbol naming convention. If either changes, offset generation silently drops symbols.

## Test/build signals
- Build signal: generated header contains `vdso_offset_*` macros for expected exported vDSO symbols.
