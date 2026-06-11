# Research: sources/llvm-project/clang/test/CodeGen/AArch64/varargs-ms.c

Source group: `group-005163-910c401a2c09`
Grouped report: `Docs/researches/groups/group-005163-910c401a2c09_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/varargs-ms.c`
- Purpose: minimal ABI test for `va_arg` lowering on AArch64 Windows/MSVC.
- Important configuration: compiled for `arm64-windows-msvc`; no target-feature gating beyond the triple.
- Important symbols: `simple_int(va_list ap)` and the expected load from `%argp.cur`, showing how the current argument pointer is used in the MS varargs layout.
- Dependencies: `<stdarg.h>` and Clang’s target-specific varargs ABI lowering.
- Integration role: protects a small but important ABI contract distinct from ELF/Darwin AArch64 behavior.
- Risks: narrow coverage; it only checks integer extraction and not pointer updates, alignment, or mixed-type varargs behavior.
- Study notes: despite its size, this file is useful because the check is ABI-structural rather than intrinsic-related.
