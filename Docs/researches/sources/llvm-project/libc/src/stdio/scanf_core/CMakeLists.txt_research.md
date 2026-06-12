# Research: sources/llvm-project/libc/src/stdio/scanf_core/CMakeLists.txt

## Purpose

This CMake file defines the scanf-core header libraries and compile-time options. It controls float parsing, positional-index mode, reader targets, converters, and stream-backed scanning support.

## Important APIs/data structures

Important build APIs include `libc_add_definition()` for `LIBC_COPT_SCANF_DISABLE_FLOAT` and `LIBC_COPT_SCANF_DISABLE_INDEX_MODE`, `add_header_library()` targets for `scanf_config`, `core_structs`, `parser`, `scanf_main`, `reader`, `string_reader`, `converter`, and `vfscanf_internal`, plus conditional `file_deps`.

## Control flow

At configure time it translates libc configuration variables into compile options, selects internal `File` or GPU/public stdio dependencies, and registers each scanf-core component as a header library with its dependency list.

## Dependencies

Dependencies include libc CMake helpers, target OS/full-build variables, `FILE` type definitions, support utilities, scanf headers, and optional public `getc`, `ungetc`, and `ferror` entrypoints for GPU builds.

## Integration points

This file is the build integration point for every scanf-core header used by `sscanf`, `vsscanf`, and `vfscanf` implementations.

## Risks

Risks include dependency drift as headers add includes, configuration mismatches that compile disabled converters, and GPU/system-file dependency differences.

## Test/build signals

Build signals are successful CMake configuration under float-enabled, float-disabled, index-enabled, index-disabled, GPU, and full-build variants.
