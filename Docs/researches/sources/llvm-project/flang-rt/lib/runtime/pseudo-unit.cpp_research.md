# Research: sources/llvm-project/flang-rt/lib/runtime/pseudo-unit.cpp

## Purpose
`pseudo-unit.cpp` provides a minimal `ExternalFileUnit` and `PseudoOpenFile` implementation for builds with `RT_USE_PSEUDO_FILE_UNIT=1`. It supports only simple output to unit 6 and marks most full file-unit operations unsupported.

## Important APIs/Data Structures
Implemented methods include pseudo versions of `ExternalFileUnit::LookUpOrCreateAnonymous`, `SetDirection`, `CloseAll`, `FlushAll`, and many unsupported stubs that crash. `PseudoOpenFile::Write` emits data with `std::printf`; read, async, open, close, truncate, wait, and positioning operations crash.

## Control Flow
When enabled, anonymous unit creation allows only `Direction::Output` on unit 6 and dynamically allocates an `ExternalFileUnit`. Output writes temporarily null-terminate the buffer, calls `printf`, restores the overwritten character, and reports all bytes written.

## Dependencies
The file includes `unit.h`, I/O error support, runtime tools, and `<cstdio>` under the pseudo-unit macro.

## Integration Points
`io-stmt.cpp` has pseudo-unit-specific cleanup in `ExternalIoStatementBase::EndIoStatement`. This file is useful for constrained runtime builds that need formatted output without a full unit map or file system.

## Risks
The implementation is intentionally incomplete. Any unexpected input, positioning, asynchronous I/O, open/close, or non-unit-6 use crashes. `PseudoOpenFile::Write` mutates the caller's buffer transiently to print as a C string, requiring writable backing memory.

## Test/Build Signals
Builds should verify the file is only active with `RT_USE_PSEUDO_FILE_UNIT`. Tests should cover simple unit 6 output and confirm unsupported operations fail predictably.
