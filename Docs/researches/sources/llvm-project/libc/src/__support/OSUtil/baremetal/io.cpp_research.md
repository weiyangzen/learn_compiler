# Research: sources/llvm-project/libc/src/__support/OSUtil/baremetal/io.cpp

## Purpose
Implements baremetal `write_to_stderr` using vendor-provided stdio cookie write support.

## Important APIs/Data Structures
The file references `__llvm_libc_stderr_cookie` and calls `__llvm_libc_stdio_write`.

## Control Flow
`write_to_stderr` casts the stderr cookie to `void *` and writes the provided string view data and size.

## Dependencies
It depends on `io.h`, FILE type declarations, `cpp::string_view`, and config macros.

## Integration Points
Assertions, diagnostics, and other libc support code can call `write_to_stderr` in baremetal builds.

## Risks
Vendor symbols must exist and follow the expected fopencookie-compatible signature. Write errors are ignored.

## Test/Build Signals
Tests should provide fake cookie/write symbols and verify byte count and buffer forwarding.
