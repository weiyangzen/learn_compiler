# Research: sources/llvm-project/libc/src/ctype/CMakeLists.txt

## Purpose
Registers narrow ctype and locale-aware ctype entrypoints.

## Important APIs/Data Structures
- `add_entrypoint_object` blocks define source/header pairs and dependencies for classification and case-conversion functions. The `LLVM_LIBC_FULL_BUILD` guard controls whether `_l` locale variants are added.

## Control Flow
CMake processes base ctype targets first, returns early outside full builds, then defines locale-specific wrappers with `locale_t` dependencies.

## Dependencies
- CMake entrypoints: `isalnum`, `isalpha`, `isascii`, `isblank`, `iscntrl`, `isdigit`, `isgraph`, `islower`, `isprint`, `ispunct`, `isspace`, `isupper`, `isxdigit`, `tolower`, `toascii`, `toupper`; plus 14 more.

## Integration Points
This file is the build integration point between individual ctype wrappers and shared `ctype_utils` support.

## Risks
- Classification behavior depends on signedness, accepted input ranges, C locale assumptions, and optional UTF-8 mode. Locale variants currently share non-locale-specific logic in the visible wrappers.

## Test/Build Signals
- Build signal is successful CMake configuration and target generation for every entrypoint named in this file.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
