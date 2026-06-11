# Research: sources/llvm-project/clang/test/CIR/CodeGen/function-target-features.c

Source group: `group-005058-50371b8b166f`
Grouped report: `Docs/researches/groups/group-005058-50371b8b166f_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/function-target-features.c`
- Purpose: ensures CIR attaches per-function target CPU/features attributes when command-line target settings differ from defaults.
- Important symbols: only `foo`; checks for `"cir.target-cpu"` and `"cir.target-features"` on the function and matching LLVM `"target-cpu"`/`"target-features"` attrs.
- Dependencies/integration: depends on x86 target parsing, feature-string serialization, and CIR attribute lowering.
- Risks/study notes: coverage is attribute presence/order, not instruction selection. It also encodes a negative case: AVX feature alone should not force a `cir.target-cpu` attribute.
