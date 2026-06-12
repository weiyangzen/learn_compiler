# Research: sources/llvm-project/libcxx/include/__cxx03/__mutex/tag_types.h

## Purpose
Defines mutex locking tag types used to disambiguate lock ownership protocols.

## Important APIs/Data Structures
`defer_lock_t`, `try_to_lock_t`, and `adopt_lock_t` are empty tag structs with explicit constructors. The corresponding tag objects are provided by the broader mutex header set.

## Control Flow
These types have no runtime algorithm. Constructors of `unique_lock`, `lock_guard`, and related utilities inspect the tag type to defer locking, attempt non-blocking locking, or adopt an already-held lock.

## Dependencies
Depends only on libc++ configuration.

## Integration Points
Included by lock wrappers and `<mutex>` so tag dispatch is shared consistently across lockable utilities.

## Risks
The tags encode caller promises; especially `adopt_lock_t` can produce undefined behavior if the lock is not already held. Accidental implicit construction is prevented by explicit constructors.

## Test/Build Signals
Build signals are overload resolution for all lock wrapper tag constructors. Test signals include defer, try-to-lock, and adopt-lock constructor behavior plus prevention of unintended implicit tag conversions.
