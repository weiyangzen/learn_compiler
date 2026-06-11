# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-abi-vector.c

Source group: `group-005719-a6720cbf085b`
Grouped report: `Docs/researches/groups/group-005719-a6720cbf085b_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/systemz-abi-vector.c`
- Purpose: comprehensive ABI test for vector and vector-like aggregate passing/returning/varargs on s390x, with and without vector facility enabled.
- Important symbols: many typedefs from 1-byte to 32-byte vector sizes, `align` global, `pass_*` functions, `pass_agg_*` functions, and `va_*` / `va_agg_*` vararg extractors.
- Configuration: multiple RUN lines cover default target, `+vector`, and CPUs z13 through z17 / arch11 through arch15; uses `CHECK` vs `CHECK-VECTOR` to distinguish ABI modes.
- Dependencies: SystemZ ABI lowering rules, vector facility availability, `__builtin_va_list` layout (`__va_list_tag`), and sret vs direct-return decisions.
- Integration role: central regression file for calling convention changes, vector alignment differences, vector-like aggregate classification, and variadic argument access rules.
- Risks: extremely sensitive to ABI lowering details and IR argument attributes; any calling-convention tweak will produce large fallout.
- Study notes: start with `align` and small `pass_*` examples to learn the no-vector vs vector ABI split, then study the `va_*` sections for register-save-area versus overflow-area handling.
