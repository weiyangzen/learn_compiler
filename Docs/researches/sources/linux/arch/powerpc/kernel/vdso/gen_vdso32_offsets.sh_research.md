# Research: sources/linux/arch/powerpc/kernel/vdso/gen_vdso32_offsets.sh

## Purpose
This script converts `nm` output from the built 32-bit vDSO shared object into C preprocessor definitions naming symbol offsets inside the image.

## Important APIs/Data Structures
- A `sed` pipeline matches symbols named `VDSO_*`.
- The output format is `#define vdso32_offset_<name> 0x<addr>`.

## Control Flow
The script reads `nm` output on stdin, normalizes leading zeroes in the symbol address, filters only `VDSO_*` symbols of the expected record shape, and prints matching `#define` lines.

## Dependencies
- Invoked by the vDSO Makefile’s `vdso32sym` rule.
- Assumes `nm` output formatting compatible with the regex.

## Integration Points
- Produces `include/generated/vdso32-offsets.h`, which lets kernel code refer to symbol offsets within the embedded 32-bit image.

## Risks
- The parser is intentionally narrow; unexpected `nm` output format changes or symbol naming changes can silently break generated headers.
- Because it is in the build pipeline, failures show up as broken or constantly-rebuilt generated artifacts.

## Test/Build Signals
- Build-time only helper; correctness is signaled by successful generation and stable reuse of `include/generated/vdso32-offsets.h`.
