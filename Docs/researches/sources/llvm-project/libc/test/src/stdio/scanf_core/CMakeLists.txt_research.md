# Research: sources/llvm-project/libc/test/src/stdio/scanf_core/CMakeLists.txt

## Purpose
This CMake file registers the `scanf_core` unit tests for parser, reader, and converter components. It also gates file-backed scanf tests based on full-build availability and overlay-mode configuration.

## Important APIs/data structures
The main CMake API is `add_libc_unittest`. The file also uses `libc_set_definition` to define `LIBC_COPT_STDIO_USE_SYSTEM_FILE` in overlay mode. Targets include `parser_test`, `reader_test`, and `converter_test`.

## Control flow
If the build is not `LLVM_LIBC_FULL_BUILD`, `use_system_file` is configured so reader/converter tests use system file APIs where needed. `parser_test` is always declared. After that, the file checks for `libc.src.__support.File.file` in full non-GPU builds; if unavailable, it returns early and skips file-based scanf sections. Otherwise it registers `reader_test` and `converter_test`.

## Dependencies
`parser_test` links `LibcScanfHelpers` and depends on parser, core structs, string view, and arg list support. `reader_test` depends on `string_reader` and string view. `converter_test` depends on converter, string reader, and string view.

## Integration points
This file is the build integration point that wires low-level scanf core tests into the `libc_stdio_unittests` suite. Its conditional compile option coordinates with source files that switch between LLVM libc and system file behavior.

## Risks
The early `return()` can hide reader/converter test coverage in full builds lacking the file target. The comment says "unvailable", but the behavior is clear. Overlay-mode behavior depends on the compile definition being consumed consistently by test sources.

## Test/build signals
Successful configuration should create the parser test unconditionally and reader/converter tests when file support is available or overlay mode supplies system file usage.
