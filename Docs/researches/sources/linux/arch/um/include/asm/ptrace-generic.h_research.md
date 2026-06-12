# Research: sources/linux/arch/um/include/asm/ptrace-generic.h

## Purpose
- Supplies UML-specific architecture glue for `ptrace-generic.h`, overriding or augmenting the generic Linux asm contract where UML needs custom behavior.

## Important APIs/Data Structures
- Key types include declared structs `pt_regs`.
- Primary callable surface includes `subarch_ptrace`, `getreg`, `putreg`, `poke_user`.
- Important constants/macros include `arch_has_single_step`, `EMPTY_REGS`, `PT_REGS_IP`, `PT_REGS_SP`, `PT_REGS_RESTART_SYSCALL`, `PT_REGS_SYSCALL_NR`, `instruction_pointer`, `PTRACE_OLDSETOPTIONS`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Preprocessor inclusion of `sysdep/ptrace.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `sysdep/ptrace.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- ABI and input-parsing behavior are worth watching because malformed command-line text or user buffers can steer early boot or low-level access paths.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
