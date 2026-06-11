# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CMakeLists.txt

Source group: `group-004866-bed6240ffaef`
Grouped report: `Docs/researches/groups/group-004866-bed6240ffaef_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CMakeLists.txt`
- Purpose: defines the `clangCIR` library build for CIR codegen.
- Important configuration: source list includes broad codegen coverage plus target-specific files; link components are `Core` and `Support`; dependencies include `MLIRCIR`, generated CIR op interfaces, OpenACC/OpenMP support libs, and LLVM IR import support.
- Dependencies: Clang AST/Basic/Lex libraries and global `MLIR_DIALECT_LIBS`.
- Integration role: build-time manifest for the CIR codegen subsystem. Presence of `CIRGenVTables.cpp`, `TargetInfo.cpp`, and target files shows they are part of the main `clangCIR` library, not optional plugins.
- Risks: missing a source here silently drops functionality from the library; reliance on `${dialect_libs}` means dialect registration/build graph must stay consistent with MLIR globals.
- Study notes: useful for scoping subsystem boundaries and discovering adjacent implementation files.
