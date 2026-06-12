# Research: sources/llvm-project/cmake/Modules/HandleDoxygen.cmake

## Purpose
This module controls optional Doxygen documentation support for LLVM projects. It finds required tools and creates a global documentation target when enabled.

## Important APIs/data structures
- Option: `LLVM_ENABLE_DOXYGEN`.
- Function: `llvm_find_program(name)` sets `LLVM_PATH_<NAME>` and `HAVE_<NAME>` cache/internal variables.
- Additional options when enabled: `LLVM_DOXYGEN_EXTERNAL_SEARCH`, `LLVM_DOXYGEN_SEARCHENGINE_URL`, and `LLVM_DOXYGEN_SEARCH_MAPPINGS`.
- Optional target: `doxygen` when `LLVM_BUILD_DOCS` is true.

## Control flow
- If Doxygen support is disabled, it emits a status message and does nothing else.
- If enabled, it searches for `dot`, requires `find_package(Doxygen)`, and, when found, may create the aggregate `doxygen` target.
- External search options are declared only under the enabled/found path.

## Dependencies
- Depends on Doxygen and optionally Graphviz `dot`.
- Depends on LLVM-wide `LLVM_BUILD_DOCS` to decide whether documentation builds by default.

## Integration points
- Included by projects that generate API documentation as part of LLVM documentation builds.
- The `doxygen` target can aggregate documentation generation across subprojects.

## Risks
- Enabling the option makes Doxygen a required package, which can fail configure on machines without it.
- Tool availability is cached internally; stale cache values can confuse repeated configure attempts.
- External search configuration is only meaningful if downstream Doxygen configs consume the variables.

## Test/build signals
- Configure signal: status says Doxygen enabled/disabled and `find_package(Doxygen REQUIRED)` succeeds when enabled.
- Build signal: the `doxygen` target exists and runs successfully when documentation builds are requested.
