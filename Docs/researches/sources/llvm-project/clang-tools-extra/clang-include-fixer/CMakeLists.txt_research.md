# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/CMakeLists.txt

## Purpose
Defines the `clangIncludeFixer` static library and includes its plugin, tool, and find-all-symbols subdirectories.

## Important APIs/Data Structures
The target sources are `IncludeFixer.cpp`, `IncludeFixerContext.cpp`, `InMemorySymbolIndex.cpp`, `FuzzySymbolIndex.cpp`, `SymbolIndexManager.cpp`, and `YamlSymbolIndex.cpp`. It links `findAllSymbols`, depends on generated driver/OpenMP targets, and links required clang libraries.

## Control Flow
CMake configures the library, attaches dependencies/link libraries, then descends into `plugin`, `tool`, and `find-all-symbols` directories.

## Dependencies
Depends on LLVM support, clang AST/basic/format/frontend/lex/parse/sema/serialization/tooling/tooling core, and `findAllSymbols`.

## Integration Points
This target is the reusable include-fixer implementation used by the standalone tool and plugin. It connects symbol databases from `find-all-symbols` to sema callbacks and formatted replacements.

## Risks
The `LLVM_LINK_COMPONENTS` entry uses lowercase `support`, while LLVM components are often capitalized elsewhere; build system normalization determines whether this is harmless. Dependency drift in Clang Sema or Format APIs can break the library even if symbol index code still compiles.

## Test/Build Signals
Primary signal is successful `clangIncludeFixer` target build and downstream tool/plugin builds. Integration tests should exercise exact/fuzzy/YAML indexes and replacement generation.
