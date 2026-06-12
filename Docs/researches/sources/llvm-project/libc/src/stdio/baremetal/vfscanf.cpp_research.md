# Research: sources/llvm-project/libc/src/stdio/baremetal/vfscanf.cpp

## Purpose
This file implements baremetal `vfscanf`, forwarding formatted input from the supplied stream to `vfscanf_internal`.

## Important APIs/Data Structures
- Uses `internal::ArgList` for varargs or supplied `va_list` handling.
- Calls `vfscanf_internal` from the baremetal scanf helper header.
- Public non-`vscanf` variants translate internal `-1` to `EOF`.

## Control Flow
Varargs variants start and wrap a `va_list`, then delegate to `vfscanf_internal`. `v*` variants wrap the incoming list directly. The result is returned, with some public wrappers converting `-1` to the stdio `EOF` macro.

## Dependencies
It depends on the public scanf header, `arg_list`, stdio macros, FILE types where applicable, libc config macros, `vfscanf_internal.h`, and `stdin` for default-input variants.

## Integration Points
These entrypoints connect the baremetal input hook and ungetc state to the shared `scanf_core` parser.

## Risks
The helper maps zero assignments to EOF, so wrapper-level EOF translation must be carefully tested against scanf semantics. `va_list` handling differs between varargs and v-functions and must respect target ABI requirements.

## Test/Build Signals
Tests should cover successful assignments, input mismatch, EOF before conversion, ungetc during scanning, and errno/error behavior when the read hook fails.
