# Research: sources/llvm-project/lldb/source/Host/linux/LibcGlue.cpp

## Purpose
Provides libc-compatible wrappers for Linux APIs that may be missing from older libc headers or runtimes, specifically process vm I/O support declared in LLDB's Linux Uio abstraction.

## Important APIs/Data Structures
- The file includes `lldb/Host/linux/Uio.h`, which declares the public glue functions.
- Implementations call Linux syscalls directly through `syscall`.
- Error behavior follows POSIX: syscall return value plus `errno`.

## Control Flow
Each wrapper forwards its arguments to the appropriate `SYS_*` constant, allowing LLDB code to call a stable function name even when libc does not expose it.

## Dependencies
Depends on `<sys/syscall.h>`, `<unistd.h>`, `<cerrno>`, and LLDB's Linux `Uio.h` declarations.

## Integration Points
Used by Linux native process memory read/write paths that rely on `process_vm_readv`/`process_vm_writev` style APIs.

## Risks
Syscall numbers and availability are kernel/architecture dependent. If the running kernel lacks the syscall, callers must handle `ENOSYS` or related errors. The glue does not add policy or retry semantics.

## Test/Build Signals
Builds should verify availability on libc versions without direct declarations. Runtime tests should cover successful memory I/O where permitted and graceful failure on kernels or sandboxes that reject the syscall.
