# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_common_test.cpp

## Purpose
`sanitizer_common_test.cpp` tests broad sanitizer_common utilities, including sorting, memory mapping/protection, internal vectors and strings, stack/TLS discovery, lower-bound helpers, path handling, randomness, reserved address ranges, and binary-name caching.

## Important APIs/Data Structures
Covered APIs include `Sort()`, `MmapAlignedOrDieOnFatalError()`, `MprotectReadOnly()`, `MprotectNoAccess()`, `InternalMmapVector`, `GetThreadStackAndTls()`, `InternalLowerBound()`, `SortAndDedup()`, `FindPathToBinary()`, `StripPathPrefix()`, `RemoveANSIEscapeSequencesFromString()`, `InternalScopedString`, `GetRandom()`, `ReservedAddressRange`, and `ReadBinaryNameCached()`.

## Control Flow
The tests build representative arrays and strings, allocate and protect pages, verify death on illegal page access, resize and compare mmap vectors, inspect main and worker thread stack/TLS bounds, compare internal lower-bound against `std::lower_bound`, parameterize sort/dedup cases, exercise platform-specific binary lookup, and map/unmap reserved ranges.

## Dependencies
It depends on gtest, sanitizer interface headers from `include/sanitizer`, sanitizer allocator/common/file/flags/libc/platform headers, pthread wrappers, and platform gates for Linux, Windows, FreeBSD, Apple, and iOS behavior.

## Integration Points
This is a central smoke and regression suite for shared sanitizer_common APIs used throughout compiler-rt sanitizer runtimes.

## Risks
Death tests and memory-protection behavior vary by platform. Thread stack/TLS checks are guarded for Linux x86_64 details. Randomness checks assume repeated calls differ, which is statistically safe but not deterministic in principle. Reserved-address-range tests include TODOs for stricter future implementations.

## Test/Build Signals
Runtime signals are passing `SanitizerCommon.*` tests, expected death-test behavior for protected memory, valid stack/TLS bounds, matching sort/lower-bound results, and successful platform-specific binary path lookup.
