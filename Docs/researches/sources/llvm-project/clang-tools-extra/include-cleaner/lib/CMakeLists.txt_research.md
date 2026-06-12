# Research: sources/llvm-project/clang-tools-extra/include-cleaner/lib/CMakeLists.txt

## Purpose
Builds the static `clangIncludeCleaner` library.

## Important APIs/data structures
Uses `set(LLVM_LINK_COMPONENTS)`, `add_clang_library`, `DEPENDS ClangDriverOptions`, `DISABLE_PCH_REUSE`, and `clang_target_link_libraries`.

## Control flow
CMake compiles the implementation sources into a static library and links against clang AST/basic/format/lex/tooling inclusion libraries.

## Dependencies
Depends on `Analysis.cpp`, `IncludeSpeller.cpp`, `FindHeaders.cpp`, `HTMLReport.cpp`, `LocateSymbol.cpp`, `Record.cpp`, `Types.cpp`, `WalkAST.cpp`, and several clang libraries.

## Integration points
Produces the library consumed by the standalone `clang-include-cleaner` tool and tests.

## Risks
PCH reuse is explicitly disabled due to a documented clang issue. Missing source additions here would leave new implementation files unbuilt.

## Test/build signals
Successful `clangIncludeCleaner` target build is the main signal; downstream tool/tests verify link completeness.
