# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/lsx/builtin-error.c

Source group: `group-005168-bbac566cbb7a`
Grouped report: `Docs/researches/groups/group-005168-bbac566cbb7a_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/lsx/builtin-error.c`
- Purpose: negative frontend test suite for LSX builtins, focused on diagnostic enforcement for missing target features, immediate-argument constness, and per-instruction range validation.
- Configuration: first `// RUN:` uses `-verify` to match inline `expected-error` comments; second `// RUN:` compiles with `-DFEATURE_CHECK` and pipes stderr to `FileCheck` to confirm the “needs target feature lsx” diagnostic for at least one builtin.
- Important symbols/configuration: the file defines a large matrix of 128-bit vector typedefs with different element types and alignments (`v16i8`, `v8i16`, `v4i32`, `v2i64`, float/double variants, plus low-alignment variants and `__m128*` aliases). The actual tests are many tiny functions that call specific `__builtin_lsx_*` operations with:
  - negative or oversized immediates to trigger range errors,
  - non-constant variables to trigger “must be a constant integer” errors,
  - sometimes both index and offset fields for memory/element ops.
- Dependencies: depends on Clang’s `-verify` comment parser, LoongArch builtin definitions in the frontend, and target feature handling for `lsx`. No external headers are needed because the file defines all vector types itself.
- Integration role: this is a frontend contract test for builtin signature metadata. It effectively documents the accepted immediate domains for many LSX instructions: shift widths, bit indices, lane selectors, shuffles, insert/extract controls, saturating/narrowing shift counts, load/store offsets, and literal immediates.
- Risks: coverage is broad but pattern-based; it checks diagnostics, not successful codegen. It can become brittle if diagnostic wording changes. One visible anomaly is the malformed comment terminator in `vmini_h` (`expected-error ...}}}`), which may be intentional tolerance or a typo, but it stands out as maintenance risk in a `-verify` file.
- Study notes: the file is best read as a catalog of builtin operand constraints rather than algorithmic code. The recurring ranges mirror operand bit-widths:
  - byte/half/word/dword shifts use `[0,7]`, `[0,15]`, `[0,31]`, `[0,63]`,
  - signed immediates often use `[-16,15]` or `[-512,511]`,
  - byte-encoded controls use `[0,255]`,
  - memory offsets reflect addressing scale, e.g. `vld`/`vst` `[-2048,2047]`, `vstelm_*` scaled subranges.
  This file is the quickest visible source here for understanding how Clang encodes LSX builtin operand validation rules.
