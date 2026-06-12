# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.path/path.member/path.decompose/empty.verify.cpp

## Purpose
Verifies that ignoring the result of `std::filesystem::path::empty()` triggers the expected nodiscard warning in C++20 and later.

## Important APIs/Data Structures
`path::empty() const noexcept` and the compiler expected-warning test mechanism.

## Control Flow
A function creates a default `path` and calls `empty()` without using the return value; the verify test expects the nodiscard diagnostic.

## Dependencies
Depends on `<filesystem>` and lit's verify-mode diagnostic checking; enabled for C++20 and later.

## Integration Points
Protects API annotations for path query observers.

## Risks
Removing or misapplying `nodiscard` would reduce diagnostic quality for ignored path query results.

## Test/Build Signals
The compile test passes only if the expected warning is emitted.
