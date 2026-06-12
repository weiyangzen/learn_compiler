# Research: sources/linux/include/linux/file.h

## Purpose
This header provides the public kernel wrapper APIs for file descriptor lookup, reference handling, fd allocation, fd installation, and combined fd/file cleanup helpers.

## Important APIs/Data Structures
`struct fd` stores a file pointer plus low-bit flags for borrowed/cloned references and position-lock ownership. Helpers include `fd_file`, `fd_empty`, `BORROWED_FD`, `CLONED_FD`, `fdput`, `fdget`, `fdget_raw`, `fdget_pos`, and `fdput_pos`. Descriptor APIs include `fget`, `fget_raw`, `fget_task`, `f_dupfd`, `replace_fd`, `set_close_on_exec`, `get_unused_fd_flags`, `put_unused_fd`, `fd_install`, `receive_fd`, and delayed `fput` helpers. `struct fd_prepare` and `FD_PREPARE` combine fd and file cleanup.

## Control Flow
Callers acquire descriptors through `fdget*()` or allocate unused fd numbers, perform work with the file pointer, then release via `fdput*()` or install the file with `fd_install()`. Cleanup classes automatically return unused fds and drop files on error paths.

## Dependencies
It depends on compiler, type, errno, cleanup, and error-pointer helpers.

## Integration Points
Syscall implementations, VFS open paths, descriptor-passing code, and file lifetime management use this header rather than the lower-level fdtable internals.

## Risks
Misinterpreting borrowed versus cloned `struct fd` references can leak file refs or cause premature `fput()`. Position-lock paths must use `fdput_pos()` when `fdget_pos()` was used.

## Test/Build Signals
Build signals include broad VFS/syscall compilation. Runtime signals include open/close/dup, fd passing, error-path cleanup, close-on-exec, and concurrent descriptor lookup tests.
