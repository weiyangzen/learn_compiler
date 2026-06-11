# Research: sources/llvm-project/clang/test/CodeGenSYCL/function-attrs.cpp

Source group: `group-005799-32cd21387a54`
Grouped report: `Docs/researches/groups/group-005799-32cd21387a54_research.md`

## `sources/llvm-project/clang/test/CodeGenSYCL/function-attrs.cpp`
- Purpose: Checks emitted function attributes for ordinary SYCL device functions and calls.
- Important symbols/config: `foo`, `bar`, `kernel_single_task`; expects shared function attr set with `convergent`, `mustprogress`, `noinline`, `nounwind`, `optnone`, while callsite callee attrs are reduced.
- Dependencies/integration/risk: Integrates SYCL kernel entry machinery with generic Clang attribute emission. Risk is over/under-propagating attrs into device code or callsites.
