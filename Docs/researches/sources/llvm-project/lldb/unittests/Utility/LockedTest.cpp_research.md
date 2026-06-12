# Research: sources/llvm-project/lldb/unittests/Utility/LockedTest.cpp

## Purpose
Validates RAII lock-handle templates for exclusive and shared access over raw pointers, shared pointers, unique pointers, and multiple mutex types.

## Important APIs/Data Structures
Uses `Locked`, `SharedLocked`, aliases `LockedPtr`, `LockedSP`, `LockedUP`, `SharedLockedPtr`, `SharedLockedSP`, `SharedLockedUP`, `std::mutex`, `std::recursive_mutex`, `std::shared_mutex`, and `llvm::sys::RWMutex`.

## Control Flow
Static assertions verify default mutex aliases, template instantiations, and copy/move traits. Runtime tests check default null handles, exclusive access blocking other locks, destruction release, move nulling, externally acquired locks, pointer flavors, shared const access, reference-counted reader locks, and RWMutex writer access.

## Dependencies
Depends on `lldb/Utility/Locked.h`, standard mutex/thread/type traits headers, LLVM RWMutex, and GTest.

## Integration Points
These wrappers protect shared LLDB state while preserving pointer-like ergonomics.

## Risks
Move/copy semantics are critical: exclusive handles are move-only, shared handles are copyable and must keep reader locks until the last copy is gone.

## Test/Build Signals
Included in `UtilityTests`; failures indicate lock ownership, const access, or mutex compatibility regressions.
