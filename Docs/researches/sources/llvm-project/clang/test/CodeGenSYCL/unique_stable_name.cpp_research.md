# Research: sources/llvm-project/clang/test/CodeGenSYCL/unique_stable_name.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/unique_stable_name.cpp`
- Purpose: Exercises `__builtin_sycl_unique_stable_name` across ordinary types, arrays, lambdas, macros, dependent contexts, and kernel naming.
- Important symbols/config: `template_param`, `lambda_in_dependent_function`, `lambda_two_dep`, `kernel_single_task`, macros `DEF_IN_MACRO`/`MACRO_CALLS_MACRO`; checks constant strings and instantiated helper functions.
- Dependencies/integration/risk: This guards stable mangling for kernel naming and compile-time reflection-like use. Study note: dependent and macro-generated lambdas must still get deterministic, context-sensitive names.
