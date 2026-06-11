# Research: sources/llvm-project/clang/test/CoverageMapping/unused_function_no_runtime_hook.cpp

Source group: `group-005800-ba74eadfb13d`
Grouped report: `Docs/researches/groups/group-005800-ba74eadfb13d_research.md`

## `sources/llvm-project/clang/test/CoverageMapping/unused_function_no_runtime_hook.cpp`
Purpose: IR-level regression that an unused static function under Fuchsia coverage generation does not force `@__llvm_profile_runtime`. Key symbol is `f0`; dependency is full driver invocation with `-fprofile-instr-generate -fcoverage-mapping`. Integration role: guards runtime-hook linkage policy, not source mapping.
