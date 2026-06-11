# Research: sources/llvm-project/llvm/include/llvm/Support/float128.h

Source group: `group-006238-e52267ade57e`
Grouped report: `Docs/researches/groups/group-006238-e52267ade57e_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/float128.h`
Compiler/target feature gate for `llvm::float128`. It conditionally defines `HAS_IEE754_FLOAT128` and aliases either `__float128` or `_Float128` when compiler macros indicate IEEE quad support and not IBM long-double format. Integration role is portability abstraction for higher-precision math types; risk is purely configuration-driven availability, so includers must feature-test instead of assuming `float128` exists.
