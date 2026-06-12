# Research: sources/linux/tools/testing/selftests/x86/sigtrap_loop.c

## Purpose
Regression-tests SIGTRAP delivery when the handler resumes at a trapping instruction, ensuring the kernel does not loop incorrectly or lose instruction-pointer state.

## Important APIs/Data Structures
Uses `sethandler()`, `sigtrap()`, `main()`, and architecture `REG_IP` macros for editing the saved instruction pointer in `ucontext_t`.

## Control Flow
`main()` installs a SIGTRAP handler and executes trapping instructions. The handler inspects and adjusts the saved IP so execution can continue through a controlled sequence, terminating if the trap count or address is unexpected.

## Dependencies
Depends on POSIX signal/ucontext support, x86 instruction pointer register names, and synchronous trap delivery.

## Integration Points
Exercises x86 debug/trap signal return behavior and validates that user handlers can repair trap context.

## Risks
Compiler code placement, instruction length assumptions, or alternate ucontext layouts can break the address comparisons; repeated traps may appear as hangs if IP is not advanced correctly.

## Test/Build Signals
Success is normal exit after the expected trap sequence; build requires GNU ucontext register definitions.
