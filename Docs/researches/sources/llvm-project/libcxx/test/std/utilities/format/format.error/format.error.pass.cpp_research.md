# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.error/format.error.pass.cpp

## Purpose
This test validates `std::format_error` as the exception type used by the formatting library.

## Important APIs/Data Structures
The central type is `std::format_error`. The test checks inheritance from `std::runtime_error`, polymorphism, constructors from `const char*` and `std::string`, copy construction, copy assignment, and `what()`.

## Control Flow
`main()` first uses static assertions for type traits. It then constructs exceptions from a C string and a `std::string`, verifies `what()`, copies each exception, assigns it, and verifies the message remains stable.

## Dependencies
The file includes `<format>`, `<type_traits>`, `<cstring>`, `<string>`, `<cassert>`, and `test_macros.h`. It is unsupported before C++20.

## Integration Points
`format_error` is thrown by parse contexts, format string validation, and formatter parsing failures. Correct `runtime_error` behavior matters for users catching standard exceptions.

## Risks
Message lifetime and copy semantics are the main behavioral risks. An implementation that stores non-owned message data or loses the message during assignment would fail these checks.

## Test/Build Signals
Success is clean runtime execution with all string comparisons passing. Static assertion failures indicate type hierarchy or polymorphism regressions.
