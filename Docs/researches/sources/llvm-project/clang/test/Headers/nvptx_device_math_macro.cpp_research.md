# Research: sources/llvm-project/clang/test/Headers/nvptx_device_math_macro.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_macro.cpp`
- Purpose: Checks that `std::fpclassify` macro/wrapper usage in NVPTX OpenMP device code lowers without spurious helper calls.
- Notes: `use_macro` expects only `llvm.fabs.f64`-style lowering and no extra calls; this catches macro-based classification regressions in the wrapper layer.
