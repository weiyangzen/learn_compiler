# Research: sources/llvm-project/lldb/source/Plugins/Process/gdb-remote/GDBRemoteErrno.def

## Purpose

`GDBRemoteErrno.def` is an X-macro definition file for the errno values used by the GDB remote file I/O protocol. It provides a stable mapping from symbolic errno names to numeric protocol values derived from GDB's `include/gdb/fileio.h`.

## Important APIs and Data Structures

The file intentionally has no include guard. Consumers must define `HANDLE_ERRNO(name, value)` before including it. Each row invokes that macro with a symbolic name such as `EPERM`, `ENOENT`, `EINTR`, or `ENAMETOOLONG` and the corresponding remote-protocol integer value. The file undefines `HANDLE_ERRNO` at the end.

## Control flow

There is no runtime control flow. At preprocessing time, the including file chooses the expansion by defining `HANDLE_ERRNO`. If the macro is missing, preprocessing fails with `#error "HANDLE_ERRNO must be defined"`. After expansion, `HANDLE_ERRNO` is undefined to avoid leaking the macro into later includes.

## Dependencies

The only dependency is the including translation unit's definition of `HANDLE_ERRNO`. The numeric values are protocol constants, not necessarily the host platform's native errno values.

## Integration points

This file is designed for code that needs to generate switch cases, lookup tables, string mappings, or conversion routines for GDB remote file I/O errno values. It integrates with packet encoding/decoding paths that must send protocol-defined error numbers instead of local OS errno numbers.

## Risks

The main risk is confusing these values with host errno constants. Some values, such as `ENOSYS` and `ENAMETOOLONG`, are protocol-defined numbers and may differ from the local C library. Adding an include guard would break the X-macro pattern because the file may need to be included multiple times with different macro definitions.

## Test/Build Signals

Build signals include successful preprocessing only when `HANDLE_ERRNO` is defined and no macro leakage afterward. Tests should verify conversion tables generated from this file return the expected protocol values and that unsupported errno values are handled by the caller's fallback path.
