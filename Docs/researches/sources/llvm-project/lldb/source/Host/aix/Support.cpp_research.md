# Research: sources/llvm-project/lldb/source/Host/aix/Support.cpp

## Purpose

`Host/aix/Support.cpp` implements the AIX procfs helper used by AIX host and host-info code. It opens a per-thread file below `/proc/<pid>/lwp/<tid>/` as an LLVM memory buffer stream and logs failures.

## Important APIs and Data Structures

- `lldb_private::getProcFile(::pid_t pid, ::pid_t tid, const llvm::Twine &file)` constructs the procfs path and returns `llvm::ErrorOr<std::unique_ptr<llvm::MemoryBuffer>>`.
- It uses `llvm::MemoryBuffer::getFileAsStream()` for the actual read.
- Failures are logged with `LLDBLog::Host`.

## Control Flow

The helper builds the path string from PID, LWP/TID, and requested file name. It attempts to open the file as a stream-backed memory buffer. If the open fails, it logs the path and system error message, then returns the failed `ErrorOr` to the caller for normal error handling.

## Dependencies

The file depends on `lldb/Host/aix/Support.h`, LLDB logging, LLVM `Twine`, and LLVM `MemoryBuffer`. It also depends on the AIX procfs layout that exposes per-LWP files under `/proc/<pid>/lwp/<tid>/`.

## Integration Points

AIX host code uses this helper to read procfs files for process/thread metadata. It centralizes path construction and logging so callers such as process enumeration, process info, and host-info discovery can focus on parsing the returned buffers.

## Risks

The helper only covers the PID/TID/LWP path shape; callers that need process-level `/proc/<pid>/<file>` access depend on overloads declared elsewhere or must pass the correct thread context. Procfs entries can disappear between path construction and reading. Returned buffers must be size-checked by callers before copying into platform structs.

## Test/Build Signals

Build signals include successful AIX compilation with the support header and LLVM support library. Runtime signals include successful reads of expected procfs files, host log messages on missing or permission-denied files, and callers correctly handling failed `ErrorOr` results.
