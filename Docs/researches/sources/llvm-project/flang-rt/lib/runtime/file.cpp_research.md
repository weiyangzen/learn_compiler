# Research: sources/llvm-project/flang-rt/lib/runtime/file.cpp

## Purpose
Implements low-level host file operations for Fortran external units: open, close, read, write, truncate, seek, asynchronous wrappers, and file property queries.

## Important APIs/Data Structures
Methods on `OpenFile` include `set_path`, `Open`, `Predefine`, `Close`, `Read`, `Write`, `Truncate`, `ReadAsynchronously`, `WriteAsynchronously`, `Wait`, `WaitAll`, `CheckOpen`, `Seek`, `RawSeek`, `SeekToEnd`, `PendingResult`, and `CloseFd`. Free functions include `IsATerminal`, `IsExtant`, `MayRead`, `MayWrite`, `MayReadAndWrite`, and `SizeInBytes`.

## Control Flow
`Open` handles scratch files, FILE-required cases, `STATUS=` modes, action inference, append/rewind positioning, terminal detection, and known-size tracking. Read/write seek to the requested offset and loop over POSIX/Windows file descriptors, tolerating transient interrupts. Async functions queue pending operations and `Wait` resolves them.

## Dependencies
Uses runtime file/memory/tools headers, magic iostat constants, `open`/`read`/`write`/`lseek`/`stat`/`access`, Windows `_open`/temporary file APIs, and errno.

## Integration Points
`ExternalFileUnit` owns `OpenFile` instances. I/O statement states call these methods for raw record and stream operations, while inquiry and extension APIs use the property functions.

## Risks
Platform differences around temporary files, binary/text mode, unlink semantics, seekability, and errno mapping are significant. Position and known-size tracking must remain synchronized with actual descriptor state.

## Test/Build Signals
Tests should cover `STATUS=` combinations, scratch files, append/rewind, read/write retry behavior, truncation, terminal/predefined units, async waits, property queries, and Windows/POSIX builds.
