# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512minmax-error.c

Source group: `group-005723-544a18ed316a`
Grouped report: `Docs/researches/groups/group-005723-544a18ed316a_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2_512minmax-error.c`
- Purpose: negative semantic test for AVX10.2 `minmax` builtins.
- Configuration: `-verify` syntax-only test on x86_64 and i386.
- Important symbols: invalid immediate cases using `256` for many widths/types, plus invalid rounding-argument cases using literal `11` on `_round_` builtins.
- Dependencies: `<immintrin.h>` and Clang’s builtin constant-argument diagnostics.
- Integration role: ensures frontend argument validation fires before codegen, which matters for constexpr/immediate-only x86 builtin APIs.
- Risks/study notes: good reference for accepted diagnostic wording: immediate range `[0, 255]` and generic `invalid rounding argument`.
