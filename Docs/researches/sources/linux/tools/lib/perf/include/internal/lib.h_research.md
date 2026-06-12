# Research: sources/linux/tools/lib/perf/include/internal/lib.h

## Purpose
Declares small internal I/O helpers used by libperf implementations.

## Important APIs/Data Structures
Declares `readn`, `writen`, and `preadn`, which are expected to perform full-length read/write operations or return error/short-read information. No data structures are defined.

## Control Flow
The header has no implementation. It establishes that callers can request exactly `n` bytes from an fd or offset-based fd read.

## Dependencies
Uses `ssize_t`, `size_t`, and `off_t` types from system headers included by translation units.

## Integration Points
`evsel.c` uses `readn` when reading perf counter values. Other libperf code can use these helpers for robust fd I/O.

## Risks
The exact retry semantics are not visible here; callers must understand whether EOF, EINTR, and partial transfers are distinguishable from hard errors. Mismatch between expected and actual behavior can corrupt perf read parsing.

## Test/Build Signals
Implementation tests should cover full reads/writes, EINTR retry, EOF before `n`, invalid fd errors, and positioned reads. Build tests ensure all users include needed system types.
