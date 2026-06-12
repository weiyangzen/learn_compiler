# Research: sources/llvm-project/clang-tools-extra/clang-doc/CMakeLists.txt

## Purpose

This CMake file defines the static `clangDoc` library, adds support/tool/benchmark subdirectories, and links clang-doc against the Clang and LLVM libraries needed for mapping, serialization, generation, and filesystem support.

## Important APIs/data structures

- `set(LLVM_LINK_COMPONENTS support BitstreamReader FrontendOpenMP)` declares LLVM components.
- `add_subdirectory(support)` and `add_subdirectory(tool)` include helper and executable builds.
- `add_clang_library(clangDoc STATIC ...)` builds the library from bitcode, generator, mapper, representation, serialization, and YAML/JSON/HTML/Markdown sources.
- `DEPENDS omp_gen ClangDriverOptions` records generated build dependencies.
- `clang_target_link_libraries()` links analysis, AST, matcher, basic, frontend, lex, tooling, tooling-core, and unified symbol resolution libraries.
- `target_link_libraries()` links `clangDocSupport`.
- Benchmarks are conditionally added under `LLVM_INCLUDE_BENCHMARKS`.

## Control flow

CMake configures LLVM components, builds support code, defines the static library, attaches Clang and local support dependencies, then adds the command-line tool. Benchmark targets are included only when enabled.

## Dependencies

The file depends on LLVM/Clang CMake macros, source files in the same directory, `clangDocSupport`, generated OpenMP and driver option targets, and optional benchmark infrastructure.

## Integration points

`clangDoc` is the central library consumed by the clang-doc tool and tests. It bundles the mapper, bitcode reader/writer, representation logic, serializers, and all generator registrations.

## Risks

Generator registration relies on all generator source files being linked into the library; removing one can make formats disappear from the registry. Missing support/tool subdirectories or link libraries will surface as build or link failures. The source list must stay aligned with new generator or representation files.

## Test/build signals

The main signal is successful configuration and build of `clangDoc`, `clang-doc`, and optional benchmarks. Runtime signals include generator discovery for YAML, Markdown, HTML, JSON, and Mustache Markdown formats, plus mapper serialization through linked Clang libraries.
