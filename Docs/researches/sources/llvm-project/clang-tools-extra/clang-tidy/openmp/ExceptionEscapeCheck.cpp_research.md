# Research: sources/llvm-project/clang-tools-extra/clang-tidy/openmp/ExceptionEscapeCheck.cpp

## Purpose
Implements `openmp-exception-escape`, warning when exceptions can escape an OpenMP structured block.

## Important APIs/Data Structures
Important APIs are `utils::ExceptionAnalyzer Tracer`, option `IgnoredExceptions`, OpenMP executable directive matchers, and `getOpenMPDirectiveName`.

## Control Flow
The constructor parses ignored exception names and configures the analyzer. Matcher finds non-standalone OpenMP executable directives with structured blocks. `check` analyzes the block and diagnoses if behavior is throwing.

## Dependencies
Depends on OpenMP AST statements, AST matchers, and clang-tidy exception analyzer utilities.

## Integration Points
Registered by `OpenMPTidyModule` and gated to OpenMP C++ with exceptions in the header.

## Risks
Risks include conservative exception analysis, ignored exception configuration parsing, and limited diagnostic location/path detail.

## Test/Build Signals
Tests should cover throwing and caught exceptions inside OpenMP regions, ignored exceptions, bad_alloc ignore behavior, standalone directives, and language gating.
