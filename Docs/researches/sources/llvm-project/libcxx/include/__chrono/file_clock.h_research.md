# Research: sources/llvm-project/libcxx/include/__chrono/file_clock.h

## Purpose

Defines libc++ filesystem-backed file clock and C++20 `chrono::file_clock` aliases.

## Important APIs and Data Structures

Aliases `chrono::file_clock` to `filesystem::_FilesystemClock`, defines `file_time<_Duration>`, and implements `_FilesystemClock` with `rep`, `period`, `duration`, `time_point`, `is_steady`, exported `now`, plus C++20 `to_sys` and `from_sys`.

## Control Flow

The file clock maps file time and system time by preserving `time_since_epoch` in the same duration. The representation uses 128-bit nanoseconds when available, otherwise long long nanoseconds.

## Dependencies

Depends on duration, system_clock, time_point, config, ratio, filesystem namespace macros, and ABI annotations.

## Integration Points

Connects `<filesystem>` timestamps to `<chrono>` C++20 file clock APIs and formatter/time-point code.

## Risks

Representation choice affects timestamp range and ABI. The identity-style sys conversion assumes libc++'s filesystem clock epoch matches system clock semantics in this implementation.

## Test/Build Signals

Tests should cover `file_time` aliases, `now` linkage, sys/file round trips, 128-bit and non-128-bit builds, and C++20 gating.
