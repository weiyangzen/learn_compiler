# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-signbit.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-signbit.c`
- Purpose: validates `__builtin_signbit` over representative double values: signed zero, finite numbers, NaNs, and infinities.
- Important symbols: CIR uses `cir.signbit` and boolean-to-int cast; LLVM checks the implementation strategy of bitcasting the double to `i64` and testing the sign bit with `icmp slt`.
- Dependencies/integration/risk/study notes: this is a pure semantic bit-pattern test; study it for confirmation that signbit is defined over NaNs and signed zero, not just ordinary ordered numeric values.
