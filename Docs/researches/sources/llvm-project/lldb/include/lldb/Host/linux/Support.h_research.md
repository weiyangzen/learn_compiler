# Research: sources/llvm-project/lldb/include/lldb/Host/linux/Support.h

## Purpose
Declares a small proc-file loading helper for platforms whose native debugging implementation reads per-process or per-thread files from a proc-style filesystem.

## Important APIs and Data Structures
`getProcFile(pid, tid, file)` returns `llvm::ErrorOr<std::unique_ptr<llvm::MemoryBuffer>>`, using LLVM error propagation and a memory buffer to carry file contents.

## Control Flow
Callers construct a pid/tid plus relative proc-file name, the implementation resolves the platform proc path, and the loaded buffer is returned or an error is propagated. This header only declares the helper.

## Dependencies
Depends on LLVM `ErrorOr`, `MemoryBuffer`, `Twine` through the function signature, and the host C library's `pid_t` type.

## Integration Points
Native process, thread, register, and auxv readers can share this helper instead of open-coding proc path construction and file reading.

## Risks
Proc path layouts and permission failures vary by kernel and security mode. Callers must handle missing buffers without assuming the inferior is dead.

## Test/Build Signals
Build coverage is platform-gated by LLDB's Host library configuration. Useful signals are a successful LLDB build for the named platform, host unit tests around process/file/socket helpers, and gdb-remote/native-process integration tests that exercise the concrete implementation behind this header.
