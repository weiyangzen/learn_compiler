# Research: sources/llvm-project/clang/test/CodeGen/X86/32bit-behavior.c

Source group: `group-005722-73db1453b935`
Grouped report: `Docs/researches/groups/group-005722-73db1453b935_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/32bit-behavior.c`
- Purpose/config: Companion strict-FP test using `-fexperimental-strict-floating-point` and explicit `-ffp-eval-method=source|double|extended` on i386 Windows with and without SSE. `addit` is checked for direct float ops in `source` mode and `fpext`/double `fadd`/`fptrunc` in `double`/`extended`.
- Integration/risks/study notes: This file documents frontend evaluation-method control rather than target math instruction selection. Important risk is check fragility if strict-FP IR patterns or the treatment of `extended` on this target changes.
