# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/builtin-alias-error.c

Source group: `group-005165-f57c892abe23`
Grouped report: `Docs/researches/groups/group-005165-f57c892abe23_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lasx/builtin-alias-error.c`
Purpose: negative compile test for LASX intrinsic aliases in Clang. The `// RUN:` line uses `%clang_cc1 -triple loongarch64 -target-feature +lasx -verify %s`, so the file is meant to fail compilation in specific ways and have `-verify` match each diagnostic exactly.

Important symbols/configuration: the only dependency is `<lasxintrin.h>`, which supplies LASX vector typedefs such as `v32i8`, `v16i16`, `v8i32`, `v4i64`, `v32u8`, `v4f64`, and the user-facing `__lasx_*` intrinsic aliases. Each tiny wrapper function calls one intrinsic three times with:
- a below-range immediate,
- an above-range immediate,
- a non-constant `var`,
and annotates the expected error. The tested families are broad: shifts/rotates, bit set/clear/reverse, add/sub/max/min/compare immediates, saturating operations, shuffle/permute controls, widen/narrow operations, lane insert/extract, load/store offsets, replicated loads, and literal constructors like `xvldi`/`xvrepli`.

Dependencies/integration role: this file exercises the interaction between the LASX header aliases and Clang’s LoongArch builtin semantic checks. It verifies that alias spellings still trigger builtin-specific constant-immediate enforcement, and that range metadata for each instruction form is wired correctly in the frontend. The diagnostic text explicitly names builtin symbols like `__builtin_lasx_xvslli_b`, so the test also checks alias-to-builtin lowering behavior.

Risks and notable details:
- The file is highly repetitive, so it is sensitive to copy/paste drift; one visible example is `xvmini_h`, whose final comment ends with `}}}` rather than `}}`, which looks like a likely typo in the verify annotation.
- Many “negative” immediates are expected to print as large unsigned values like `4294967295`; that is intentional coverage for how the builtin validator formats out-of-range constants for unsigned-encoded operands.
- Memory-form tests check both raw offset bounds and element-index bounds separately (`xvst*elm_*`), which is useful because those constraints are distinct and easy to regress independently.

Study notes: treat this as a catalog of LASX immediate constraints. The allowed ranges reveal encoding widths and operand semantics:
- element-width shifts use `[0,7]`, `[0,15]`, `[0,31]`, `[0,63]`;
- signed small immediates use `[-16,15]`;
- many unsigned arithmetic/compare immediates use `[0,31]`;
- byte control fields often use `[0,255]`;
- load/store offsets use signed architectural windows such as `[-2048,2047]`, with scaled variants for half/word/dword element accesses;
- lane selectors shrink with lane count: `[0,31]`, `[0,15]`, `[0,7]`, `[0,3]`;
- narrowing/packing shift counts extend up to `[0,127]` for qword-from-128-bit style forms.
This makes the file useful both as a regression suite and as a quick reference for LASX builtin immediate validation rules exposed through Clang’s headers.
