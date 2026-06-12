# Research: sources/linux/lib/tests/string_kunit.c

## Purpose
This file is the KUnit regression and optional benchmark suite for core kernel string and memory helpers. It covers fixed-width memset variants, string length/search/compare helpers, safer copy and concatenation APIs, nonstring conversion helpers, and suffix matching.

## Important APIs/Data Structures
The suite exercises `memset16`, `memset32`, `memset64`, `strlen`, `strnlen`, `strchr`, `strnchr`, `strrchr`, `strspn`, `strcspn`, `strcmp`, `strncmp`, `strcasecmp`, `strncasecmp`, `strscpy`, `strscpy_pad`, `strcat`, `strncat`, `strlcat`, `strtomem`, `strtomem_pad`, `memtostr`, `memtostr_pad`, and `strends`. The helper `strscpy_check()` validates copied characters, terminators, padding, and poisoned guard bytes. Optional benchmark code uses `bench_lens`, `STRING_BENCH()`, and `STRING_BENCH_BUF()` when `CONFIG_STRING_KUNIT_BENCH` is enabled.

## Control Flow
Each `string_test_*` function prepares a focused buffer shape, calls one string helper, and asserts exact results with KUnit. Alignment and page-end cases for length/search helpers use `vmalloc()` with offsets near the end of a page. Compare tests use static 2048-byte buffers and a controlled change point. The benchmark cases allocate one maximum buffer, fill deterministic random non-NUL data, and time repeated calls with preemption disabled.

## Dependencies
The file depends on KUnit, slab/vmalloc allocation, string helpers, random state helpers, timing APIs, `PAGE_ALIGN`, and optional `CONFIG_STRING_KUNIT_BENCH`.

## Integration Points
It registers a suite named `string` via `kunit_test_suites()`. The benchmark test cases are always listed but skip unless the benchmark config is enabled.

## Risks
The tests intentionally touch boundary-sensitive string behavior; incorrect terminator, padding, or fortify semantics can break callers broadly. Benchmark timing disables preemption and should remain optional. The `vmalloc()` tests rely on valid page-end placement to catch overread-prone implementations.

## Test/Build Signals
Successful build requires the KUnit and string APIs to compile together. Runtime success shows the kernel string helpers preserve exact return values, buffer contents, and guard bytes across normal, truncating, empty, and long-string cases.
