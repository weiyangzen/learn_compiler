# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-nullptr.c

## Purpose
This negative C17 test ensures `modernize-use-nullptr` does not warn in a C mode where `nullptr` is unavailable.

## Important APIs/Data Structures
The only code is a C function assigning `NULL` to `char *`.

## Control Flow
The `RUN` line invokes `clang-tidy` in C17 mode and pipes output to `count 0`, requiring no diagnostics.

## Dependencies
It depends on `<stddef.h>`, C17 language-mode detection, the clang-tidy binary, and the `count` test utility.

## Integration Points
The file validates the language-version guard for the check when processing C source.

## Risks
Without this guard, clang-tidy could suggest invalid C17 code or create noisy diagnostics for C projects.

## Test/Build Signals
The pass signal is exactly zero clang-tidy output.
