# Research: sources/llvm-project/clang/include/clang/CIR/Dialect/CMakeLists.txt

Source group: `group-004798-4aaf0892e3c6`
Grouped report: `Docs/researches/groups/group-004798-4aaf0892e3c6_research.md`

## `sources/llvm-project/clang/include/clang/CIR/Dialect/CMakeLists.txt`
- Purpose: build rules for CIR dialect docs and pass TableGen outputs.
- Important symbols/config: custom `add_clang_mlir_doc(...)` workaround, `add_custom_target(clang-cir-doc)`, `add_subdirectory(IR)`, `mlir_tablegen(Passes*.inc ...)`, `add_public_tablegen_target(MLIRCIRPassIncGen)`.
- Dependencies: MLIR tablegen tooling and Clang/MLIR build-tree conventions (`CLANG_BINARY_DIR`, `MLIR_MAIN_SRC_DIR`, `MLIR_INCLUDE_DIR`).
- Integration role: generates CIR dialect/pass documentation and pass declaration/C API include fragments used by the build.
- Risks: custom doc-generation function exists because stock MLIR helper assumptions do not fit CIR’s directory layout; that makes build behavior more bespoke and easier to break during refactors.
- Study notes: if generated pass headers seem missing, this file is the first build source to inspect.
