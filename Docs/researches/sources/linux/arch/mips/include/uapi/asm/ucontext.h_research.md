# Research: sources/linux/arch/mips/include/uapi/asm/ucontext.h

## Purpose
Defines the MIPS user-context structure used by signal delivery and context restoration, including the extensible tail format used for extra architectural state such as MSA.

## Important APIs/Data Structures
Important structures are `struct extcontext`, `struct msa_extcontext`, and `struct ucontext`, plus the magic numbers `MSA_EXTCONTEXT_MAGIC` and `END_EXTCONTEXT_MAGIC`.

## Control Flow
The file defines a fixed historic `ucontext` prefix, then describes how variable-length extended-context records are chained after it so signal handlers and libc can parse or skip optional state blocks.

## Dependencies
Depends on earlier UAPI signal types such as `stack_t`, `sigset_t`, and `struct sigcontext`. It is coupled to kernel signal-frame layout code and userspace context-unwinding logic.

## Integration Points
Integrated by signal delivery/return paths, MSA save-restore code, debuggers, unwinders, and C libraries implementing `getcontext`/`setcontext`-adjacent behavior.

## Risks
The extensible tail is designed for forward compatibility, so magic values and size fields must remain trustworthy. A wrong struct layout here breaks signal handlers in ways that are difficult to diagnose.

## Test/Build Signals
Build signal is UAPI header inclusion and compatibility with signal code. Runtime confidence comes from signal-frame, MSA context, and unwinder tests rather than file-local execution.
