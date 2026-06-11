# Research: sources/llvm-project/clang/test/SemaCXX/ppc-pair-mma-types.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ppc-pair-mma-types.cpp`
PowerPC MMA-type restrictions test for `__vector_quad` and `__vector_pair`: illegal value use in parameters, returns, fields, templates, lambdas, throws, and trailing return types, while pointer use / `new` / casts stay allowed. It is highly target- and ABI-specific, using `pwr10` builtins and layout-sensitive vector types. Integration is target semantic restrictions for opaque accelerator types; risk is high because misuse must diagnose without blocking legal pointer manipulation.
