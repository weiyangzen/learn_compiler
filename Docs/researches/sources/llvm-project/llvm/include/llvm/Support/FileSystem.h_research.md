# Research: sources/llvm-project/llvm/include/llvm/Support/FileSystem.h

Source group: `group-006233-90609669b769`
Grouped report: `Docs/researches/groups/group-006233-90609669b769_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/FileSystem.h`
- Purpose: LLVM’s large cross-platform filesystem abstraction, returning `std::error_code`, `ErrorOr`, or `Expected` instead of exceptions.
- Important symbols/config: platform `file_t` and `kInvalidFile`; status types `basic_file_status`/`file_status`; enums `file_type`, `perms`, `AccessMode`, `CreationDisposition`, `FileAccess`, `OpenFlags`, `LockKind`; utilities for path ops, temp files, locking, hashing, mmap (`mapped_file_region`), file descriptors/native handles, and iterators (`directory_iterator`, `recursive_directory_iterator`, `TempFile`, `FileLocker`).
- Dependencies/integration: depends on `Error.h`, `ErrorOr.h`, `ErrorHandling.h`, `UniqueID.h`, `MD5.h`, chrono/time helpers, and config macros. This header underpins much of LLVM’s tooling, object IO, temp-file management, and VFS-adjacent functionality.
- Risks/study notes: semantics are heavily platform-specific, especially symlinks, permissions, rename atomicity, native handles, and timestamp precision; several APIs are explicitly subject to TOCTOU (`getPotentiallyUnique*`); iterator advancement is error-code based rather than `operator++`, and misuse commonly shows up around ignoring returned errors.
