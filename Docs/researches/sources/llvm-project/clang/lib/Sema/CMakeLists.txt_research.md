# Research: sources/llvm-project/clang/lib/Sema/CMakeLists.txt

Source group: `group-004960-3304d3d994b2`
Grouped report: `Docs/researches/groups/group-004960-3304d3d994b2_research.md`

## `sources/llvm-project/clang/lib/Sema/CMakeLists.txt`
- Purpose: build definition for the `clangSema` library and generated inputs used by Sema.
- Important configuration:
  - `LLVM_LINK_COMPONENTS`: `Core`, `Demangle`, `FrontendHLSL`, `FrontendOpenMP`, `MC`, `Support`, `TargetParser`.
  - TableGen step: `clang_tablegen(OpenCLBuiltins.inc -gen-clang-opencl-builtins ...)` producing `ClangOpenCLBuiltinsImpl`.
  - `add_clang_library(clangSema ...)` enumerates implementation units, including `AnalysisBasedWarnings.cpp`, `CheckExprLifetime.cpp`, `CodeCompleteConsumer.cpp`, and many `Sema*.cpp` files.
  - `DEPENDS`: generated artifacts and option tables (`ClangOpenCLBuiltinsImpl`, `acc_gen`, `omp_gen`, `ClangDriverOptions`).
  - `LINK_LIBS`: `clangAPINotes`, `clangAST`, `clangAnalysis`, `clangAnalysisLifetimeSafety`, `clangBasic`, `clangEdit`, `clangLex`, `clangSupport`.
- Dependencies and integration role:
  - Confirms `AnalysisBasedWarnings.cpp` relies on `clangAnalysis` and explicit `clangAnalysisLifetimeSafety`.
  - Shows lifetime-safety is a first-class link dependency of Sema, not a plugin or optional external library.
  - Build ordering matters because generated OpenCL/OpenACC/OpenMP artifacts are prerequisites.
- Risks / maintenance points:
  - This file is a manual manifest; adding or moving Sema sources requires explicit edits here.
  - Link dependency drift is a likely source of breakage when new analysis code starts using additional libraries.
  - Generated dependency names are part of the ABI/build contract for the Sema target.
- Study notes:
  - Use this as the authoritative boundary for what lives inside `clangSema`.
  - The presence of both `clangAnalysis` and `clangAnalysisLifetimeSafety` helps explain why lifetime-related checks appear in otherwise Sema-local sources.
