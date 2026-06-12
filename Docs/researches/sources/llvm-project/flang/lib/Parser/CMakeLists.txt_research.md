# Research: sources/llvm-project/flang/lib/Parser/CMakeLists.txt

## Purpose

This CMake file defines the `FortranParser` Flang library target. It collects the parser, prescanner, preprocessor, parse-tree, message, source, OpenACC/OpenMP parser support, and unparsing implementation files into one build target.

## Important APIs and data structures

The central build API is `add_flang_library(FortranParser ...)`. The target source list includes parser units such as `Fortran-parsers.cpp`, `executable-parsers.cpp`, `expr-parsers.cpp`, `io-parsers.cpp`, `program-parsers.cpp`, OpenACC/OpenMP parser files, parse-tree and provenance support, preprocessing and prescanning, token sequence handling, and unparse support.

The target declares `DISABLE_PCH_REUSE`, a `PRECOMPILE_HEADERS` list, `LINK_LIBS`, `LINK_COMPONENTS`, and `DEPENDS`.

## Control flow

CMake processes the `add_flang_library` invocation to create and configure the `FortranParser` target. It adds all listed `.cpp` files to the library, disables reuse of precompiled headers for this target, configures specific parser headers for precompilation, links the target against `FortranSupport`, links LLVM components `Support`, `FrontendOpenACC`, and `FrontendOpenMP`, and adds generated-table dependencies `omp_gen` and `acc_gen`.

## Dependencies

The parser library depends on the Flang support library, LLVM support components, LLVM frontend OpenACC/OpenMP components, and generated OpenMP/OpenACC artifacts. The precompiled headers are `flang/Parser/parsing.h`, `parse-tree.h`, `provenance.h`, `message.h`, and `parse-tree-visitor.h`.

## Integration points

`FortranParser` is a foundational frontend library consumed by Flang parser tooling and higher-level compiler frontend components. OpenACC and OpenMP parser support is integrated directly in this target, with explicit generated-file dependencies ensuring required grammar or directive metadata exists before compilation.

## Risks

Source-list omissions cause parser features to fail at link time or disappear from the target. Dependency omissions can create flaky parallel builds when generated OpenACC/OpenMP files are needed before compilation. `DISABLE_PCH_REUSE` and the selected precompiled headers affect build performance and compatibility; changing them can expose header-order or PCH reuse issues.

## Test and build signals

Build signals include successful construction of `FortranParser`, correct generation of `omp_gen` and `acc_gen`, and link resolution for `FortranSupport`, `FrontendOpenACC`, `FrontendOpenMP`, and LLVM Support. Functional signals come from parser tests covering Fortran syntax, preprocessing, messages, OpenACC/OpenMP directives, parse-tree construction, and unparsing.
