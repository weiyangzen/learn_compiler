# Research: sources/llvm-project/libc/src/stdio/baremetal/file_internal.h

## Purpose
This header provides the baremetal stdio internal I/O shim used by the platform's stdio entrypoints. It wraps embedding-provided read/write hooks and implements the minimal `ungetc` plumbing required by the C standard.

## Important APIs/Data Structures
- Defines `FileIOResult` with `value`, `error`, `has_error()`, and a `size_t` conversion.
- Declares `push_ungetc_value` and `pop_ungetc_value`.
- Defines inline `ungetc_internal`, `read_internal`, and `write_internal`.
- Calls `__llvm_libc_stdio_read` and `__llvm_libc_stdio_write` from OSUtil I/O support.

## Control Flow
`read_internal` first handles zero-size reads, then consumes one pending `ungetc` byte if available, then calls the embedding read hook for the remaining bytes. Negative hook returns are converted to positive errno values while preserving any byte already supplied by `ungetc`. `write_internal` delegates to the write hook and converts negative returns to errors.

## Dependencies
It depends on `FILE`, `cpp::string_view`, OSUtil I/O hooks, common support, and libc configuration macros.

## Integration Points
Baremetal `fgetc`, `fgets`, `fread`, `scanf`, `fputc`, `fputs`, `fwrite`, and printf internals route through this header. It is the boundary between LLVM libc stdio and board- or embedding-specific I/O callbacks.

## Risks
Only a single pushed-back byte is supported by the companion implementation, and error state is not stored on a `FILE` object. Partial reads combined with an ungetc byte can return data and an error simultaneously, so callers must preserve both value and error semantics.

## Test/Build Signals
Tests should exercise zero-size reads, ungetc consumption, hook errors, partial reads/writes, and stdin-only ungetc behavior. Build signals include availability of `__llvm_libc_stdio_read/write` for the baremetal target.
