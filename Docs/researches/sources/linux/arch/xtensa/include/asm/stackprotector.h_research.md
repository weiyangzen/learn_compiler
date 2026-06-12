# Research: sources/linux/arch/xtensa/include/asm/stackprotector.h

## Purpose
- Implements the Xtensa boot-time stack-canary initialization contract used by GCC stack protector support.

## Important APIs/Data Structures
- Exports `__stack_chk_guard` and inline helper `boot_init_stack_canary()`.

## Control Flow
- `boot_init_stack_canary()` pulls a fresh random canary, stores it in `current->stack_canary`, and mirrors it into the global guard expected by compiler-generated checks.
- The comments document the architectural limitation that Xtensa uses a single global guard rather than per-task hardware state on SMP.

## Dependencies
- Relies on generic stackprotector helpers such as `get_random_canary()` and a valid current task pointer.

## Integration Points
- Called from non-returning early boot code before normal task execution proceeds with stack-protected functions.

## Risks
- Must remain inline and be called only from non-returning paths; using it incorrectly can leave early code running with an uninitialized guard.

## Test/Build Signals
- Build signal is successful stack-protector linkage.
- Runtime signal is absence of false-positive canary failures during boot and task startup.
