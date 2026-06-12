# Research: sources/llvm-project/libc/src/stdio/gpu/getchar.cpp

## Purpose
This GPU stdio implementation provides `getchar` by forwarding the operation to host-side services through LLVM libc RPC.

## Important APIs/Data Structures
- Exports `LLVM_LIBC_FUNCTION` for `getchar`.
- calls `file::read` for one byte and returns `EOF` unless one byte is received.
- Uses GPU stream identity helpers when a `FILE *` must cross the RPC boundary.

## Control Flow
It reads a byte through RPC, checks the byte count, and returns the byte or EOF.

## Dependencies
It depends on the matching public stdio header, GPU `file.h` or `vfprintf_utils.h`, RPC client support, FILE type headers where needed, stdio macros for EOF-returning functions, and common LLVM libc macros.

## Integration Points
This file is registered by `src/stdio/gpu/CMakeLists.txt` and participates in the GPU stdio backend, where device code relies on host RPC handlers for real file and console work.

## Risks
The wrapper generally does not set device errno, so host failures are represented mainly through return values. RPC opcode mismatches, target-specific varargs layout, pointer tagging assumptions, and short transfer handling are the primary risks.

## Test/Build Signals
Tests should exercise `getchar` against host RPC handlers, including standard stream routing, regular file handles, success/failure return values, and short-transfer or formatting edge cases.
