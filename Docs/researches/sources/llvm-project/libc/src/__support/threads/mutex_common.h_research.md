# Research: sources/llvm-project/libc/src/__support/threads/mutex_common.h

## Purpose
Defines common mutex error values shared by mutex implementations.

## Important APIs/Data Structures
`MutexError` enumerates `NONE`, `BUSY`, `DEADLOCK`, `TIMEOUT`, `UNLOCK_WITHOUT_LOCK`, `BAD_LOCK_STATE`, and `OVERFLOW`.

## Control Flow
This header contains only the enum declaration.

## Dependencies
Depends on libc config macros.

## Integration Points
Used by platform mutexes, condition variables, and public API wrappers that translate internal status to errno-style results.

## Risks
Adding or reordering enum values can affect code that stores or switches on the enum. The enum currently does not encode platform errno values directly.

## Test/Build Signals
Compile coverage comes from all mutex users. Behavioral tests should verify public APIs map each internal error to the expected standard return code.
