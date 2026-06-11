# Research: sources/llvm-project/clang/lib/Headers/hresetintrin.h

Source group: `group-004935-579f7f2ee1c9`
Grouped report: `Docs/researches/groups/group-004935-579f7f2ee1c9_research.md`

## `sources/llvm-project/clang/lib/Headers/hresetintrin.h`
Purpose: x86 intrinsic wrapper for the `HRESET` instruction.

Important symbols/configuration:
- Hard include discipline:
  - errors unless included via `<x86gprintrin.h>` (`__X86GPRINTRIN_H`)
- Defined only when `__has_extension(gnu_asm)` is true.
- Default attributes: always inline, nodebug, target feature `"hreset"`.
- Exposes one intrinsic: `_hreset(int __eax)`

Dependencies/integration role:
- Thin frontend header that maps a C call to inline GNU asm: `hreset $0` with operand in `eax`.
- Part of Clang’s x86 intrinsic-header stack rather than a standalone API.

Risks:
- GNU asm requirement means availability differs by frontend mode.
- Uses inline asm instead of a builtin, so parsing/constraint behavior is toolchain-sensitive.
- The mask semantics are entirely delegated to the CPU instruction; the header performs no validation.

Study notes:
- This is a canonical “one instruction, one wrapper” header.
- The target attribute allows using the intrinsic in TU code even when the whole file is not globally compiled for `hreset`.
