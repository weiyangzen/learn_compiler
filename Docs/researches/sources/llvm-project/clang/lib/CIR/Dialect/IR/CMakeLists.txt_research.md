# Research: sources/llvm-project/clang/lib/CIR/Dialect/IR/CMakeLists.txt

Source group: `group-004867-cde25a9c8690`
Grouped report: `Docs/researches/groups/group-004867-cde25a9c8690_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/IR/CMakeLists.txt`
- Builds the `MLIRCIR` library from `CIRAttrs.cpp`, `CIRDialect.cpp`, `CIRMemorySlot.cpp`, `CIRTypes.cpp`, and `CIRDataLayout.cpp`.
- Important configuration:
  - Generated dependencies: `MLIRCIROpsIncGen`, `MLIRCIRTypeConstraintsIncGen`, `MLIRCIREnumsGen`, `MLIRCIROpInterfacesIncGen`, `MLIRCIRLoopOpInterfaceIncGen`.
  - Public link surface includes MLIR IR/data-layout/function/loop interfaces plus `MLIRCIRInterfaces` and `clangAST`.
- Integration role: this is the main library definition for CIR IR semantics and its generated artifacts.
- Risks:
  - Build correctness depends on generated `.inc` products being available and in sync with handwritten code.
  - `MLIRCIRInterfaces` appears in `LINK_LIBS PUBLIC` twice; harmless in many build systems, but worth noting as duplication.
- Study notes:
  - This CMake file is the concise map of what constitutes the CIR IR layer versus support libraries in sibling directories.
