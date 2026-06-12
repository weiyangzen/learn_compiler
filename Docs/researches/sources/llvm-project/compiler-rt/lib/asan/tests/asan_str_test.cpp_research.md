# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_str_test.cpp

## Purpose
This gtest file validates ASan checking for string, wide-string, comparison, concatenation, overlap, and numeric-conversion libc functions.

## Important APIs/Data Structures
It defines `global_string`, `global_string_length`, OOB test helpers around `StrLenOOBTestTemplate`, `RunStrChrTestImpl`, `RunStrCmpTest`, `RunStrNCmpTest`, `OverlapErrorMessage`, `RunAtoiOOBTest`, and `RunStrtolOOBTest`. Function-pointer typedefs let the same logic cover multiple libc entry points.

## Control Flow
The tests allocate strings with controlled terminators and redzones, run valid calls, then use `EXPECT_DEATH` around OOB reads/writes or overlapping arguments. Coverage includes `strlen`, `wcslen`, `strnlen`, `strdup`, `strndup`, `strcpy`, `strncpy`, `strchr`/`index`, `strcmp` families, `strcat` families, `atoi` families, and `strtol`/`strtoll`.

## Dependencies
It depends on libc string functions, platform availability macros, ASan interceptors, and helper allocators/report regexes from `asan_test_utils.h`.

## Integration Points
It is compiled as part of the instrumented ASan unit tests. The tests exercise both compiler instrumentation and interceptor wrappers around libc functions.

## Risks
Libc behavior varies across platforms, especially GNU/BSD extensions, locale-aware paths, and availability of `strnlen`, `strdup`, or case-insensitive comparisons. Death-test regexes must track ASan report wording for overlapping arguments and OOB accesses.

## Test/Build Signals
Passing tests confirm that ASan catches string-function accesses through poisoned redzones and reports overlap errors where expected, while preserving normal libc semantics for valid calls.
