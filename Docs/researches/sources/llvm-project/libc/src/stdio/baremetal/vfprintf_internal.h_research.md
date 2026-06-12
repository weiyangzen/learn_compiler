# Research: sources/llvm-project/libc/src/stdio/baremetal/vfprintf_internal.h

## Purpose
This header implements the baremetal formatted-output core used by `printf`, `fprintf`, `vprintf`, and `vfprintf`. It adapts `printf_core` writers to the baremetal stream write hook.

## Important APIs/Data Structures
- Defines `internal::write_hook(cpp::string_view, void *)` calling `__llvm_libc_stdio_write`.
- Defines template `vfprintf_internal<use_modular>`.
- Uses a fixed 1024-byte stack buffer with `printf_core::FlushingBuffer` and `printf_core::Writer`.
- Maps printf internal errors to `libc_errno` and checks for `int` overflow.

## Control Flow
The helper creates a flushing writer over the stack buffer, calls either `printf_main` or `printf_main_modular`, maps any formatting error, flushes buffered bytes to the stream, maps flush errors, validates the return count fits in `int`, and returns the count.

## Dependencies
It depends on FILE types, `CPP/limits`, `CPP/string_view`, OSUtil I/O, `arg_list`, errno support, printf core structures, error mapping, main formatting functions, and writer utilities.

## Integration Points
All baremetal formatted-output entrypoints route through this header. It is also declared as a header library in baremetal CMake for reuse without a separate object file.

## Risks
The write hook treats non-positive hook results as raw return values and partial writes as `FILE_WRITE_ERROR`; embeddings must match that convention. The stack buffer size affects flushing frequency. Modular template selection must align with available printf modules.

## Test/Build Signals
Tests should exercise normal formatting, partial write errors, negative hook errors, flush failures, modular formatting, and count overflow. Build coverage should instantiate both template modes when modular printf is enabled.
