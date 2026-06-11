# Research: sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-float.c

Source group: `group-005068-178579f3fa81`
Grouped report: `Docs/researches/groups/group-005068-178579f3fa81_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenBuiltins/builtin-float.c`
- Purpose: covers floating builtins that map to LLVM numeric intrinsics or libc entry points, plus ordered/unordered comparison builtins across float, double, mixed, and `__fp16`.
- Important symbols: `cir.frexp`, `cir.modf`, `cir.call_llvm_intrinsic "powi"`, and `cir.cmp` predicates for `__builtin_isgreater` family; `modff128` is notable because CIR/LLVM call a library function rather than an LLVM intrinsic.
- Dependencies/integration/risk/study notes: integration spans tuple-return intrinsics (`frexp`, `modf`), scalar/vector FP comparisons, and promotion rules (`__fp16` to float, float to double in mixed comparisons); main risks are return-value extraction order, ABI handling of exotic FP types, and incorrect ordered/unordered predicate selection.
