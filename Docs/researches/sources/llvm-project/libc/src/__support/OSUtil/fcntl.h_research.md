# Research: sources/llvm-project/libc/src/__support/OSUtil/fcntl.h

## Purpose
Declares internal OS utility wrappers for `fcntl`, `open`, and `close`.

## Important APIs/Data Structures
The APIs are `internal::fcntl(int fd, int cmd, void *arg = nullptr)`, `internal::open(const char *, int, mode_t)`, and `internal::close(int)`, all returning `ErrorOr<int>`.

## Control Flow
This header contains declarations only.

## Dependencies
It depends on `mode_t`, `ErrorOr`, and config macros.

## Integration Points
Platform implementations, such as Linux `fcntl.cpp`, provide these wrappers for File and other OS support code.

## Risks
Only `fcntl` is implemented in the listed Linux source; open/close definitions must come from other platform files not in this work item. Callers need to handle `ErrorOr` rather than errno side effects.

## Test/Build Signals
Build tests should verify declarations resolve to platform definitions. Unit tests should check error propagation through `ErrorOr`.
