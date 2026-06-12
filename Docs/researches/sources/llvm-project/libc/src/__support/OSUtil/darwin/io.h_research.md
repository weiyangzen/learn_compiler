# Research: sources/llvm-project/libc/src/__support/OSUtil/darwin/io.h

## Purpose
Provides Darwin `write_to_stderr` using a raw write syscall.

## Important APIs/Data Structures
The API is inline `write_to_stderr(cpp::string_view msg)`.

## Control Flow
The function calls `syscall_impl` with syscall number `4`, fd `2`, message pointer, and message size.

## Dependencies
It depends on `cpp::string_view`, config macros, and Darwin `syscall.h`.

## Integration Points
Diagnostics and assertion paths include OSUtil `io.h`, which selects this file on Apple platforms.

## Risks
The syscall number is hard-coded as `4 /*SYS_write*/` rather than using a named macro. Write errors and short writes are ignored.

## Test/Build Signals
Darwin tests should verify stderr output in a subprocess or captured fd and ensure the raw syscall compiles for the target architecture.
