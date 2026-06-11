# Research: sources/llvm-project/clang/lib/CodeGen/CMakeLists.txt

Source group: `group-004886-47824fa7995a`
Grouped report: `Docs/researches/groups/group-004886-47824fa7995a_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CMakeLists.txt`
- Purpose: builds the `clangCodeGen` library and declares its LLVM link components, source inventory, and generated-header dependencies.
- Important configuration: `LLVM_LINK_COMPONENTS` pulls in a broad backend/toolchain surface including IR, IPO/LTO, target backends, instrumentation, linker, passes, and object support. `add_clang_library(clangCodeGen ...)` lists all compilation units, including `CGVTT.cpp`, `CGVTables.cpp`, `CodeGenABITypes.cpp`, and `CodeGenAction.cpp`.
- Dependencies: generated dependencies include `vt_gen`, `intrinsics_gen`, `ClangDriverOptions`, and transitively `target_parser_gen`; library links include `clangAST`, `clangAnalysis`, `clangBasic`, `clangFrontend`, `clangLex`, and `clangSerialization`.
- Integration role: this file shows that vtable/VTT code lives in the central CodeGen library, not in an ABI-specific satellite. It also shows how broad the downstream dependency surface is for this subsystem.
- Risks: the MSVC ARM64 workaround only targets `CGBuiltin.cpp`; build-flag assumptions are compiler/version/arch-specific. Source-list membership is ABI/tooling relevant because missing a file here changes the exported CodeGen library surface.
- Study notes: use this file to scope neighboring implementation files and understand which LLVM subsystems CodeGen is allowed to depend on.
