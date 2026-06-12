# Research: sources/linux/arch/m68k/include/asm/current.h

## Purpose
This header defines how m68k code retrieves the current task pointer and exposes the current stack pointer register binding.

## Important APIs/Data Structures
On MMU builds, `current` is a dedicated register variable bound to `%a2`. On non-MMU builds, `get_current()` returns `current_thread_info()->task`, and `current` becomes a macro expanding to that helper. The header also binds `current_stack_pointer` to the `sp` register.

## Control Flow
The main control flow is compile-time selection between register-resident and computed current-task lookup. Runtime access on MMU builds is effectively free register access; non-MMU builds dereference thread-info state.

## Dependencies
The non-MMU path depends on `linux/thread_info.h` and a valid `current_thread_info()` implementation. Both paths assume the arch entry code preserves the expected register conventions.

## Integration Points
This header is part of the fundamental task/context ABI used by nearly all kernel code, especially scheduler, syscall, and low-level exception code.

## Risks
The `%a2` reservation on MMU systems is a strong ABI constraint between C and assembly. Any mismatch with entry code or compiler expectations would break the definition of `current` globally.

## Test/Build Signals
Signals are broad but indirect: successful compilation of kernel code using `current`, correct task accounting, and stable exception/syscall handling.
