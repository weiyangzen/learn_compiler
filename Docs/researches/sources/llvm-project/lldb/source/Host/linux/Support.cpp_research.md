# Research: sources/llvm-project/lldb/source/Host/linux/Support.cpp

## Purpose
Implements a small Linux procfs helper for opening `/proc` files as LLVM memory buffers.

## Important APIs/Data Structures
- `lldb_private::getProcFile(pid, tid, file)` builds a procfs path and returns `llvm::ErrorOr<std::unique_ptr<llvm::MemoryBuffer>>`.
- Overloads declared in the header likely route pid-only access through this implementation.

## Control Flow
The function constructs `/proc/<pid>/...` or `/proc/<pid>/task/<tid>/...` depending on the provided IDs, logs the path, and calls `llvm::MemoryBuffer::getFileAsStream` so procfs pseudo-files are read as streams.

## Dependencies
Depends on `lldb/Host/linux/Support.h`, LLDB host logging, and LLVM `MemoryBuffer`/`Twine` utilities.

## Integration Points
Used by Linux host process discovery to read `stat`, `status`, `cmdline`, and `environ`, and by other Linux host code needing procfs contents.

## Risks
Procfs reads can fail because of permissions, process exit races, or missing files. Streaming is important for pseudo-files; replacing it with normal file-size-based reads can break procfs behavior.

## Test/Build Signals
Linux tests should read known proc files for the current process, verify tid-specific path construction, and handle missing pid/tid errors without crashes.
