# Research: sources/llvm-project/libc/src/unistd/getopt.cpp

## Purpose
Implements POSIX `getopt` without GNU argv reordering extensions.

## Important APIs/Data Structures
Key internals are `RefWrapper`, `GetoptContext`, `OptstringParser`, `getopt_r`, global `optarg`/`optind`/`optopt`/`opterr`, test-only `set_getopt_state`, and public `getopt`.

## Control Flow
`getopt_r` advances through the current argv element using `optpos`, handles `--`, matches options against parsed optstring entries, reports illegal or missing arguments, sets `optarg` for inline or following arguments, and updates `optind`/`optpos`.

## Dependencies
Direct includes are `src/unistd/getopt.h`, `src/__support/CPP/optional.h`, `src/__support/CPP/string_view.h`, `src/__support/File/file.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/stdio/fprintf.h`, `src/stdio/stderr.h` and additional local headers.

## Integration Points
Integrated by nearby libc entrypoints and build targets that include `sources/llvm-project/libc/src/unistd/getopt.cpp`; callers rely on the declared namespace/API contract rather than a standalone executable.

## Risks
The implementation is intentionally POSIX-only. Global state is not thread-local in this file, and error reporting depends on `opterr` plus `stderr`/test-injected streams.

## Test/Build Signals
Build signals are successful compilation of targets including `sources/llvm-project/libc/src/unistd/getopt.cpp` and focused libc tests that exercise the covered API paths and edge cases.
