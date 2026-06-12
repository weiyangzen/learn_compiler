# Research: sources/linux/arch/powerpc/kernel/vdso/gen_vdso64_offsets.sh

## Purpose
This script is the 64-bit counterpart to the 32-bit offset generator. It turns `nm` output for the built 64-bit vDSO image into preprocessor constants for symbol offsets.

## Important APIs/Data Structures
- Uses a `sed` filter keyed on `VDSO_*` symbol names.
- Emits `#define vdso64_offset_<name> 0x<addr>`.

## Control Flow
The script consumes `nm` output from stdin, normalizes address formatting, filters matching symbols, and prints C header definitions for each exported `VDSO_*` symbol.

## Dependencies
- Called by the vDSO Makefile’s `vdso64sym` rule.
- Assumes stable `nm` output structure and symbol naming conventions.

## Integration Points
- Generates `include/generated/vdso64-offsets.h` for use by kernel code that needs offsets into the embedded 64-bit vDSO object.

## Risks
- Build-time parsing is regex-based and brittle against tool output changes.
- Any mismatch between symbol production in the linker script and this filter leaves downstream code with missing offsets.

## Test/Build Signals
- Build-only helper.
- Success is indicated by stable generation of `include/generated/vdso64-offsets.h` during vDSO builds.
