# Research: sources/llvm-project/libc/src/__support/OSUtil/fuchsia/io.h

## Purpose
Provides Fuchsia test-only stderr logging for libc support code.

## Important APIs/Data Structures
The API is inline `write_to_stderr(cpp::string_view msg)`.

## Control Flow
When `LIBC_COPT_TEST_USE_ZXTEST` is set, it calls `__sanitizer_log_write`. When `LIBC_COPT_TEST_USE_GTEST` is set, it writes to `std::cerr`. Otherwise compilation errors because the file is intended only for tests.

## Dependencies
It depends on `cpp::string_view`, config macros, `<iostream>`, and `<zircon/sanitizer.h>`.

## Integration Points
OSUtil `io.h` selects this file on Fuchsia test configurations.

## Risks
This is not a production Fuchsia I/O implementation. It pulls in C++ iostreams for gtest mode and depends on sanitizer logging for zxtest mode.

## Test/Build Signals
Builds should define exactly one supported test macro. Tests should verify output reaches the selected framework logging path.
