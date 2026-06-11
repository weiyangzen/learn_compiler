# Research: sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CMakeLists.txt

Source group: `group-004799-2b9fe78073d2`
Grouped report: `Docs/researches/groups/group-004799-2b9fe78073d2_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/IR/CMakeLists.txt`
Purpose: local build glue for generating CIR dialect headers/docs outside MLIR’s normal directory assumptions. Important configuration: `mlir_tablegen` for ops/types/dialect/enums/attrs/type constraints, `clang_tablegen` for `CIRLowering.inc`, public targets `MLIRCIROpsIncGen`, `MLIRCIREnumsGen`, `MLIRCIRTypeConstraintsIncGen`, and dialect docs generation. Dependencies: CMake, MLIR/Clang tablegen infrastructure, `CIROps.td`, `CIRTypeConstraints.td`. Integration role: ensures generated `.inc` files consumed by the CIR headers in this subset exist and are wired into `mlir-headers`. Risks/study notes: this is a workaround copy of MLIR helper behavior; changes to upstream `add_mlir_dialect` conventions may need manual syncing here.
