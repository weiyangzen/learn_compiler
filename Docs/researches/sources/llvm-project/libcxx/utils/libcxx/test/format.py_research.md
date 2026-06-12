# Research: sources/llvm-project/libcxx/utils/libcxx/test/format.py

## Purpose
This module implements the libc++ lit test format, translating file suffixes and integrated test directives into build, verify, run, benchmark, and generated-test commands.

## Important APIs and Data Structures
`CxxStandardLibraryTest` subclasses `lit.formats.FileBasedTest`. Helper APIs include `_getTempPaths()`, `_checkBaseSubstitutions()`, `_executeScriptInternal()`, `_validateModuleDependencies()`, and `parseScript()`. Supported test suffixes include `.pass.cpp`, `.compile.pass.cpp`, `.compile.fail.cpp`, `.link.pass.cpp`, `.link.fail.cpp`, `.verify.cpp`, `.bench.cpp`, `.sh.*`, and `.gen.*`.

## Control Flow
`getTestsForPath()` filters unsupported filenames and expands `.gen.*` tests by running the generator. `execute()` selects command steps based on suffix. `parseScript()` adds default and libc++ substitutions, parses `FILE_DEPENDENCIES`, `ADDITIONAL_COMPILE_FLAGS`, conditional additional flags, and `MODULE_DEPENDENCIES`, copies dependencies, prepends module precompile commands when needed, applies substitutions, and returns shell commands.

`_executeShTest()` handles unsupported/no-execute behavior and delegates to lit's shell runner. `_generateGenTest()` runs a generator test, splits output into generated files using `//---` or `#---` delimiters, and yields tests for each generated file.

## Dependencies
It imports `lit`, `lit.formats`, `libcxx.test.config`, `os`, and `re`. It depends on lit internals such as `TestRunner`, base substitutions, and shell test execution.

## Integration Points
This is the execution engine for libc++ conformance and support tests. It integrates with DSL probes, module source directories, benchmark result parsing, and lit features such as `verify-support` and benchmark mode features.

## Risks
The module uses lit internal APIs, so lit changes can break parsing or execution. Required substitutions must be configured correctly before tests run. Module dependency handling eagerly expands compile flags and assumes only `std` and `std.compat`. Generated-test splitting asserts every output line belongs to a delimited file.

## Test/Build Signals
Signals include correct lit discovery for supported suffixes, expected unsupported results for missing verify/bench support, successful command expansion, module precompilation for tests with `MODULE_DEPENDENCIES`, and generated tests producing stable subfiles.
