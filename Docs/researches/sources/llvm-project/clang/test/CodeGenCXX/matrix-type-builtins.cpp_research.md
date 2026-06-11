# Research: sources/llvm-project/clang/test/CodeGenCXX/matrix-type-builtins.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/matrix-type-builtins.cpp`
Exercises C++ codegen for matrix builtins under `-fenable-matrix` on `x86_64-apple-darwin`, centered on `matrix_t`, `MyMatrix`, `transpose`, column-major load/store wrappers, and conversion helpers like `UnsignedWrapper` and `remove_pointer`. The checks validate lowering to `llvm.matrix.transpose`, `llvm.matrix.column.major.load`, and `.store` with correct vector widths, row/column constants, stride extension (`zext`/`sext`), `sret` behavior, and template instantiation; main risk area is silent ABI/codegen drift in constant-expression arguments, wrapper conversions, and pointer element-type deduction.
