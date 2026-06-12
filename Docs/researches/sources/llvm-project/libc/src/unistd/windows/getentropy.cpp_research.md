# Research: sources/llvm-project/libc/src/unistd/windows/getentropy.cpp

## Purpose
Implements the Windows backend for the LLVM libc `getentropy` unistd entrypoint.

## Important APIs/Data Structures
The important API is `LLVM_LIBC_FUNCTION` for `getentropy`; this file also uses Windows headers and status/error translation.

## Control Flow
The implementation calls the Windows security/randomness API path, validates the requested length, returns 0 on success, and sets `libc_errno` with `-1` on failure.

## Dependencies
Direct includes are `src/unistd/getentropy.h`, `hdr/errno_macros.h`, `src/__support/common.h`, `src/__support/libc_errno.h`, `Windows.h`, `bcrypt.h`, `ntstatus.h`.

## Integration Points
Integrated by the Windows unistd CMake target and the shared declaration in `src/unistd/getentropy.h`.

## Risks
Risks are Windows API availability, NTSTATUS-to-errno mapping, and keeping the libc contract consistent with the Linux implementation.

## Test/Build Signals
Build signals are Windows target compilation and `getentropy` tests that cover success and platform failure paths.
