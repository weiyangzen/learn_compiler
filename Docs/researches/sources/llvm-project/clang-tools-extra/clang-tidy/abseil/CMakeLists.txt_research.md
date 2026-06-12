# Research: sources/llvm-project/clang-tools-extra/clang-tidy/abseil/CMakeLists.txt

## Purpose
`abseil/CMakeLists.txt` defines the static clang-tidy Abseil module library and its link dependencies.

## Important APIs/Data Structures
Important build declarations are `set(LLVM_LINK_COMPONENTS support FrontendOpenMP)`, `add_clang_library(clangTidyAbseilModule STATIC ...)`, `LINK_LIBS clangTidy clangTidyUtils`, `DEPENDS omp_gen ClangDriverOptions`, and `clang_target_link_libraries()` with Clang analysis, AST, matcher, lex, tooling, and transformer libraries.

## Control Flow
CMake collects all listed Abseil check source files plus the module registration file and duration rewriter into a static library, links it against clang-tidy core/utils and required Clang libraries, and records generated dependency targets.

## Dependencies
It depends on LLVM/Clang CMake macros, the presence of all listed `.cpp` files, clang-tidy core libraries, and generated OpenMP/driver-option targets.

## Integration Points
This build file integrates the Abseil checks into the broader clang-tidy build and provides the object library whose anchor is force-linked by the main binary.

## Risks
Adding or removing Abseil check sources requires updating this list and the module registration consistently. Missing generated dependencies can cause parallel build ordering failures. Static library dead-stripping still requires anchor integration elsewhere.

## Test/Build Signals
Build signals are successful configuration and compilation of `clangTidyAbseilModule`. Link signals are resolution of AST matcher, transformer, flow-sensitive analysis, and clang-tidy symbols.

