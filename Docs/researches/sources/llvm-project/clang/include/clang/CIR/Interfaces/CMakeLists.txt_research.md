# Research: sources/llvm-project/clang/include/clang/CIR/Interfaces/CMakeLists.txt

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Interfaces/CMakeLists.txt`
Purpose: build glue for generating CIR attr/op/type interfaces outside MLIR’s native tree assumptions. Important configuration: helper functions `add_clang_mlir_attr_interface`, `add_clang_mlir_op_interface`, `add_clang_mlir_type_interface`, and registrations for `ASTAttrInterfaces`, `CIROpInterfaces`, `CIRLoopOpInterface`, `CIRTypeInterfaces`. Dependencies: MLIR tablegen and `mlir-generic-headers` target. Integration role: ensures generated `.inc` interface files are available to consuming headers. Risks/study notes: target naming differs slightly across helper kinds; like the CIR dialect CMake, it is a local workaround that may drift from upstream MLIR conventions.
