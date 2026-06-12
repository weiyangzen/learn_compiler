# Research: sources/llvm-project/libcxx/include/__filesystem/file_time_type.h

## Purpose
This header defines the timestamp type used by filesystem last-write-time APIs.

## Important APIs/Data Structures
It aliases `std::filesystem::file_time_type` to `chrono::time_point<_FilesystemClock>`.

## Control Flow
There is no runtime logic. The typedef is gated on C++17 and placed in the filesystem namespace.

## Dependencies
It depends on `<__chrono/file_clock.h>`, `<__chrono/time_point.h>`, and `<__config>`.

## Integration Points
`directory_entry`, `operations.h`, and platform filesystem implementations use this type for reading and setting last modification time.

## Risks
Clock representation and epoch are defined by `_FilesystemClock`, so ABI and conversion behavior depend on chrono internals.

## Test/Build Signals
Compile tests should verify the alias exists in C++17, works with `last_write_time`, and supports min/max/sentinel comparisons used by `directory_entry`.
