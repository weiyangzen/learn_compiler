# Research: sources/llvm-project/clang/lib/Tooling/Refactoring/CMakeLists.txt

Source group: `group-005008-b084b5d89042`
Grouped report: `Docs/researches/groups/group-005008-b084b5d89042_research.md`

## `sources/llvm-project/clang/lib/Tooling/Refactoring/CMakeLists.txt`

- Purpose: declares the `clangToolingRefactoring` library target and its source/link dependencies.
- Important configuration: source list includes core selection/change files plus extract/rename implementations; `LLVM_LINK_COMPONENTS` is `Support`.
- Dependencies: links against `clangAST`, `clangASTMatchers`, `clangBasic`, `clangFormat`, `clangLex`, `clangRewrite`, `clangToolingCore`, `clangUnifiedSymbolResolution`; target also depends on `omp_gen`.
- Integration role: build manifest for the refactoring sublibrary under clang tooling.
- Risks: any missing source here prevents code from being compiled into the library; link set shows this component depends directly on formatting and rewrite layers, not just tooling core.
- Study notes: good compact map of submodule boundaries and external clang library coupling.
