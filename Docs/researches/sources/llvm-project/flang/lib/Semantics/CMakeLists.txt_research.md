# Research: sources/llvm-project/flang/lib/Semantics/CMakeLists.txt

## Purpose
This CMake file defines the `FortranSemantics` library and enumerates the semantic analysis, canonicalization, checking, symbol, type, and rewrite source files that make up Flang's semantics component.

## Important APIs/data structures
The primary build API is `add_flang_library(FortranSemantics ...)`. The listed sources include the files in this work item (`assignment.cpp`, `attr.cpp`, directive canonicalizers, and checkers) plus many adjacent semantic passes. The target declares precompiled headers for central semantic headers such as `semantics.h`, `type.h`, `openmp-modifiers.h`, `expression.h`, `tools.h`, and `symbol.h`.

## Control flow
CMake collects all listed `.cpp` files into one library target. `DISABLE_PCH_REUSE` and `PRECOMPILE_HEADERS` configure compilation behavior. `DEPENDS` ensures generated OpenACC/OpenMP files are available before compilation. `LINK_LIBS` and `LINK_COMPONENTS` connect the target to parser, support, evaluation, LLVM support, OpenMP/OpenACC frontend, and target parser libraries.

## Dependencies
The target depends on generated `acc_gen` and `omp_gen`, links `FortranSupport`, `FortranParser`, and `FortranEvaluate`, and uses LLVM components `Support`, `FrontendOpenMP`, `FrontendOpenACC`, and `TargetParser`.

## Integration points
Any semantics `.cpp` file added or removed from the library must be reflected here. The files researched in this group become part of Flang's semantic pipeline through this library target and are made available to higher-level compiler drivers through downstream link dependencies.

## Risks
Omitting a source file can produce link failures or silently drop a semantic pass if no symbol is referenced. Generated OpenACC/OpenMP include dependencies are required by files that include generated clause/directive maps. Precompiled header changes can expose stale build assumptions if headers are reordered or removed.

## Test/build signals
The main signal is successful configuration and compilation of `FortranSemantics`. Link failures catch missing object files or libraries. OpenMP/OpenACC semantic tests indirectly validate that generated dependencies and frontend components are correctly wired.
