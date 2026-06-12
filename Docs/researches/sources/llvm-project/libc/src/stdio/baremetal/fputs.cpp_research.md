# Research: sources/llvm-project/libc/src/stdio/baremetal/fputs.cpp

## Purpose
This file implements baremetal `fputs`, writing a null-terminated string to the supplied stream.

## Important APIs/Data Structures
- Uses `cpp::string_view` to measure the input string.
- Calls `write_internal` from baremetal `file_internal.h`.
- Uses `EOF` on partial write and `libc_errno` for hook errors.

## Control Flow
The function writes the string bytes and checks that the reported byte count matches the string length. `It does not append a newline.` Any short write returns `EOF`; otherwise it returns `0`.

## Dependencies
It depends on the public `fputs.h` header, stdio macros, FILE type headers where applicable, errno support, common/config macros, baremetal file internals, and `stdout` for `puts`.

## Integration Points
This is a direct user of the baremetal write hook and provides the string-output layer used by applications targeting the baremetal stdio backend.

## Risks
Null input strings are not checked. Partial writes do not update stream state because the backend has no `File` object state. For `puts`, string and newline writes can fail independently.

## Test/Build Signals
Tests should cover full writes, partial string writes, newline write failure for `puts`, errno propagation, and behavior with empty strings.
