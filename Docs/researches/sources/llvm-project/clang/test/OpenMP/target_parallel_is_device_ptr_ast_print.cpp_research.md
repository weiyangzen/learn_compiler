# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_is_device_ptr_ast_print.cpp

Source group: `group-005938-5652cec438d4`
Grouped report: `Docs/researches/groups/group-005938-5652cec438d4_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_is_device_ptr_ast_print.cpp`
- Purpose: AST-print regression test for `is_device_ptr` on `target parallel`, ensuring Clang reprints normalized source correctly, including `this->` qualification and template instantiations.
- Important symbols/configuration: `SA::func`, template `tmain`, and `main` apply `is_device_ptr` to pointers, pointer references, arrays, array references, struct arrays, and const arrays (`k`, `z`, `aa`, `raa`, `g`, `rg`, `da`).
- `CHECK` lines validate printed source rather than IR: member references become `this->k`, `this->z`, etc., and template instantiations are printed concretely for `tmain<int>` and `tmain<int *>`.
- Dependencies/integration: depends on `-ast-print`, PCH replay, and OpenMP parsing. The same source is checked under both `-fopenmp` and `-fopenmp-simd`.
- Integration role: ensures OpenMP clause AST nodes preserve enough information for stable pretty-printing after semantic analysis and after serialization/deserialization through PCH.
- Risks: pretty-printer output is formatting-sensitive; harmless printer normalization changes can break checks. The file does not test diagnostics, only accepted forms and printed canonicalization.
- Study notes: this file is useful for understanding what Clang considers valid `is_device_ptr` operands syntactically and how member/reference decay is represented after semantic processing.
