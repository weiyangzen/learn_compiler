# Research: sources/llvm-project/clang/unittests/CIR/CMakeLists.txt

Source group: `group-006115-76845136860c`
Grouped report: `Docs/researches/groups/group-006115-76845136860c_research.md`

## `sources/llvm-project/clang/unittests/CIR/CMakeLists.txt`
- Purpose: defines CIR unit-test target and MLIR include setup.
- Important configuration: sets `MLIR_INCLUDE_DIR` and `MLIR_TABLEGEN_OUTPUT_DIR`, adds include directories, then declares `CIRUnitTests` with `ControlFlowTest.cpp`, `PointerLikeTest.cpp`, `RecordTypeMetadataTest.cpp`, `UnionTypeSizeTest.cpp`; links `MLIRCIR`, `CIROpenACCSupport`, `MLIRIR`, `MLIROpenACCDialect`, `MLIRParser`; LLVM component `Core`.
- Dependencies/integration: only added when parent `clang/unittests/CMakeLists.txt` enables CIR; relies on MLIR-generated headers in build tree.
- Risks/study notes: direct `include_directories` scope is broad; build breakage is likely if MLIR include/tablegen paths shift.
