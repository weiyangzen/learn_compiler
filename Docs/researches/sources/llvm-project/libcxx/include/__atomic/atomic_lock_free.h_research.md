# Research: sources/llvm-project/libcxx/include/__atomic/atomic_lock_free.h

## Purpose
Defines standard lock-free property macros or constants used by `<atomic>` to report whether atomic specializations are always lock-free on the target.

## Important APIs/Data Structures
Exposes `ATOMIC_*_LOCK_FREE` style values through libc++ configuration and compiler builtins. The important data is the set of integral lock-free level macros consumed by aliases and user code.

## Control Flow
The header maps compiler/platform atomic lock-free information into the standard macro surface. It has compile-time selection rather than runtime control flow.

## Dependencies
Depends on libc++ config and compiler-provided atomic lock-free definitions.

## Integration Points
Included by `<atomic>` and `aliases.h`, especially for choosing C++20 lock-free signed/unsigned aliases.

## Risks
Incorrect macro values misrepresent platform guarantees and can change alias selection. Cross-compiler differences in builtin lock-free reporting are the main portability concern.

## Test/Build Signals
Build tests should assert macro presence and values across target architectures, and alias tests should verify consistency with `is_always_lock_free`.
