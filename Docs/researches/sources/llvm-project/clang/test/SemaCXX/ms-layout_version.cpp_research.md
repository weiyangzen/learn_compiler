# Research: sources/llvm-project/clang/test/SemaCXX/ms-layout_version.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms-layout_version.cpp`
- `Purpose / integration`: Attribute applicability/range test for `__declspec(layout_version(n))`, including CUDA/HIP/SPIR-V device compilation paths.
- `Key points`: Accepted on classes only; warned on enums/vars/typedefs/lambdas; values `18` and `20` are out of bounds, and missing argument is rejected. Integration role is frontend attribute parsing across host/device setups.
