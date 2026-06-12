# Research: sources/linux/arch/mips/include/asm/stackprotector.h

## Purpose
Provides the arch hook that initializes GCC stack protector state on MIPS. It binds the generic random canary source to both the task-local `stack_canary` field and the global `__stack_chk_guard` symbol expected by generated code.

## Important APIs/Data Structures
The file contributes an include path and guard but no additional API surface in this snapshot.

## Control Flow
The only executable path is `boot_init_stack_canary()`, which must be inlined into a non-returning boot path. It fetches a random canary, stores it into `current`, and mirrors the value into the global guard used by compiler-emitted checks.

## Dependencies
The header has no direct includes in this snapshot, so its dependencies are mostly implicit: compiler support, surrounding include order, and external definitions referenced by its declarations or macros.

## Integration Points
Used during early boot and task setup when stack protector support is enabled. It depends on `current`, `get_random_canary()`, and compiler instrumentation expecting `__stack_chk_guard`.

## Risks
The header notes a core limitation: on SMP the global guard prevents per-task canaries. Calling the initializer from a returning context or before `current` is valid would break the instrumentation contract.

## Test/Build Signals
The file is mostly compile-time metadata or macro glue, so validation comes more from successful inclusion and downstream use than from direct unit-style execution.
