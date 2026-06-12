# Research: sources/linux/arch/um/include/asm/thread_info.h

## Purpose
- Supplies UML-specific architecture glue for `thread_info.h`, overriding or augmenting the generic Linux asm contract where UML needs custom behavior.

## Important APIs/Data Structures
- Key types include declared structs `thread_info`.
- Important constants/macros include `THREAD_SIZE_ORDER`, `THREAD_SIZE`, `INIT_THREAD_INFO`, `TIF_SYSCALL_TRACE`, `TIF_SIGPENDING`, `TIF_NEED_RESCHED`, `TIF_NOTIFY_SIGNAL`, `TIF_RESTART_BLOCK`, `TIF_MEMDIE`, `TIF_SYSCALL_AUDIT`.

## Control Flow
- This header has no standalone runtime path; consumers either expand its macros/inlines at compile time or link against the extern declarations it advertises.
- Preprocessor inclusion of `asm/types.h`, `asm/page.h`, `asm/segment.h`, `sysdep/ptrace_user.h` shapes the active definitions before any caller compiles.

## Dependencies
- It directly includes `asm/types.h`, `asm/page.h`, `asm/segment.h`, `sysdep/ptrace_user.h`, which indicates whether it depends mainly on generic kernel helpers, UML shared glue, or host-side wrappers.
- Most dependencies are architecture glue points: generic asm headers provide defaults, and this file narrows them for UML where needed.

## Integration Points
- Integration happens implicitly whenever generic kernel code includes the UML asm directory and picks up these overrides instead of another architecture's behavior.

## Risks
- Memory-layout assumptions are sensitive here, so off-by-one ranges, stale sync markers, or wrong protection bits can turn into hard-to-debug guest faults.
- ABI and input-parsing behavior are worth watching because malformed command-line text or user buffers can steer early boot or low-level access paths.

## Test/Build Signals
- There are no self-tests in the header itself; successful compilation of its includers is the main signal that its contract is still valid.
