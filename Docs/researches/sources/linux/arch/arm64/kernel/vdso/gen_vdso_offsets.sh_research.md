# Research: sources/linux/arch/arm64/kernel/vdso/gen_vdso_offsets.sh

## Purpose
- Converts `nm` output from the built vDSO into C preprocessor macros naming symbol offsets within the shared object.

## Important APIs/Data Structures
- Emits lines of the form `#define vdso_offset_<name> 0x<offset>` for symbols matching `VDSO_<name>`.
- Uses a single `sed` expression to normalize leading zeros and filter relevant symbol records.

## Control Flow
- Reads `nm` output from stdin, extracts symbol/value pairs for global data symbols named `VDSO_*`, and prints preprocessor definitions.

## Dependencies
- Used by the vDSO Makefile rule that pipes `nm` output through this script.
- Assumes the `nm` symbol format used by the kernel build.

## Integration Points
- Produces `include/generated/vdso-offsets.h`, which downstream code can include without needing to parse the ELF at runtime.

## Risks
- The script is format-sensitive; changes in symbol naming or `nm` output format would silently alter or empty the generated header.
- Only symbols matching the exact regex are exported, so naming discipline in the vDSO ELF is important.

## Test/Build Signals
- The script exists specifically because doing this logic inline in Make would cause perpetual rebuilds; that comment explains its build-system role.
- Deterministic sorted output from the Makefile rule is a useful build reproducibility signal.
