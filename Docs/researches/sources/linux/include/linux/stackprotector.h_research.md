# Research: sources/linux/include/linux/stackprotector.h

## Purpose
This header provides stack-canary initialization helpers for architectures using the kernel stack protector.

## Important APIs/Data Structures
Important APIs are `get_random_canary()` and `boot_init_stack_canary()`. They interact with the per-task or per-CPU stack canary storage selected by architecture headers.

## Control Flow
`get_random_canary()` obtains a random unsigned long and masks the low byte to zero to avoid C-string termination issues. `boot_init_stack_canary()` seeds the boot task's canary using the generated value, with the architecture-specific storage update supplied by included asm support.

## Dependencies
It depends on random number generation, scheduler/task state, and architecture stack-protector support through `asm/stackprotector.h`.

## Integration Points
The header is used during early boot and task setup paths that need the stack protector guard value initialized before protected functions execute.

## Risks
Risks include initializing too late, weak entropy early in boot, architecture storage not matching compiler expectations, and canary reuse across contexts where separate guards are expected.

## Test/Build Signals
Signals include `CONFIG_STACKPROTECTOR` builds, early boot without stack protector failures, architecture canary placement tests, and compiler-generated stack-check code reading the expected guard.
