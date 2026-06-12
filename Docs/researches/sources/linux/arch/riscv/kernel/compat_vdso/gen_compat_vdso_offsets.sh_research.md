# Research: sources/linux/arch/riscv/kernel/compat_vdso/gen_compat_vdso_offsets.sh

## Purpose
Converts `nm` output from the compat VDSO debug shared object into C preprocessor macros that define symbol offsets.

## Important APIs/Data Structures
- A single `sed` expression transforms lines matching `__vdso_*` symbols into `#define compat__vdso_*_offset 0x...`.
- Uses `LC_ALL=C` for stable parsing behavior.

## Control Flow
The script reads standard input, filters matching symbol lines, and prints formatted macros. The surrounding Makefile sorts the output afterward before writing `include/generated/compat_vdso-offsets.h`.

## Dependencies
Depends on GNU/POSIX shell behavior, `sed`, and the symbol naming convention of the compat VDSO debug image.

## Integration Points
Forms the bridge between the linked compat VDSO ELF and generated kernel headers that need exact symbol offsets.

## Risks
- Parsing is format-sensitive; changes in `nm` output shape or symbol naming would silently break header generation.

## Test/Build Signals
- Invoked by the `quiet_cmd_compat_vdsosym` rule in the local Makefile.
- Output stability is reinforced by `LC_ALL=C sort` in the caller.
