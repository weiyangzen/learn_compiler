# Research: sources/linux/arch/um/include/asm/syscall-generic.h

## Purpose
- Supplies UML-specific architecture glue for `syscall-generic.h`, overriding or augmenting the generic Linux asm contract where UML needs custom behavior.

## Important APIs/Data Structures
- Primary callable surface includes `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_return_value`, `syscall_set_return_value`, `syscall_get_arguments`, `syscall_set_arguments`, `regs_return_value`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Call sites most often enter through helpers such as `syscall_get_nr`, `syscall_set_nr`, `syscall_rollback`, `syscall_get_return_value`, `syscall_set_return_value`, `syscall_get_arguments`, with all execution happening in the including compilation unit.
- Preprocessor inclusion of `asm/ptrace.h`, `linux/err.h`, `linux/sched.h`, `sysdep/ptrace.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `asm/ptrace.h`, `linux/err.h`, `linux/sched.h`, `sysdep/ptrace.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- ABI and input-parsing behavior are worth watching because malformed command-line text or user buffers can steer early boot or low-level access paths.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
