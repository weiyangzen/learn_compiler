# Research: sources/llvm-project/clang/test/Headers/nvptx_device_math_sin_cos.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/nvptx_device_math_sin_cos.cpp`
- Purpose: Confirms `std::sin/std::cos` and `sin/sinf` inside OpenMP target regions all map to CUDA device math entry points.
- Notes: The templated `test_sin_cos<T>` plus explicit target regions exercise both overload resolution and suffixed C APIs; checks also guard against accidentally calling host mangled wrappers.
