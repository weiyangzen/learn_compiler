# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-std-print-fmt.cpp

## Purpose
This test verifies `modernize-use-std-print` when replacement functions are configured to `fmt::print` and `fmt::println` instead of standard names.

## Important APIs/Data Structures
The fixtures include `<cstdio>`, string headers, `printf`/`fprintf` calls, and custom options for replacement function names and `PrintHeader`.

## Control Flow
The check rewrites simple and newline-ending `printf`/`fprintf` calls. It should insert `<fmt/core.h>`, convert format strings to `{}` syntax, and route newline-ending calls to `fmt::println`.

## Dependencies
It depends on configured replacement options, format conversion, `<fmt/core.h>` header insertion, and `FILE *` handling for fprintf-style calls.

## Integration Points
The file validates that print modernization can target a non-standard print library while reusing the same call and format conversion logic.

## Risks
The check could hard-code `std::print`, omit the custom header, or mishandle the output stream/file argument for `fprintf`.

## Test/Build Signals
Passing requires fixes to `fmt::print` and `fmt::println` plus insertion of `<fmt/core.h>`.
