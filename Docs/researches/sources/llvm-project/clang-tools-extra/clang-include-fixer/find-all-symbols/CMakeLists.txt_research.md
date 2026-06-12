# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/find-all-symbols/CMakeLists.txt

## Purpose
Defines the `findAllSymbols` static library and descends into its standalone tool subdirectory.

## Important APIs/Data Structures
The target includes symbol collection, macro collection, action setup, header mapping, path config, pragma handling, STL header mapping, and symbol info serialization sources.

## Control Flow
CMake builds the library from listed source files, attaches generated dependencies, links clang AST/matcher/basic/frontend/lex/tooling components, and adds the `tool` subdirectory.

## Dependencies
Depends on LLVM Support and FrontendOpenMP plus clang AST, ASTMatchers, Basic, Frontend, Lex, and Tooling libraries.

## Integration Points
`clangIncludeFixer` links this library to read and query symbol databases. The standalone find-all-symbols tool uses the same collection implementation.

## Risks
Source additions to symbol collection must be reflected here or they will not build into the library. The dependency on generated driver/OpenMP targets mirrors include-fixer and can affect build ordering.

## Test/Build Signals
Build success of `findAllSymbols` and its tool is the main signal. Runtime tests should verify headers, macros, path remapping, and YAML symbol output.
