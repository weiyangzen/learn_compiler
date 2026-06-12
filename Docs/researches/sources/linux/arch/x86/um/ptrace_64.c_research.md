# Research: sources/linux/arch/x86/um/ptrace_64.c

## Purpose
- Implements x86 runtime, tooling, or UML behavior scoped to `sources/linux/arch/x86/um/ptrace_64.c`.

## Important APIs/Data Structures
- Key local symbols: putreg, poke_user, getreg, peek_user, __FRAME_OFFSETS, FLAG_MASK
- Preprocessor-visible definitions include: __FRAME_OFFSETS, FLAG_MASK
- Exposed or relied-on interfaces are informed by includes such as: linux/mm.h, linux/sched.h, linux/errno.h, linux/regset.h, asm/ptrace.h, linux/uaccess.h, registers.h, asm/ptrace-abi.h

## Control Flow
- Primary callable units include: putreg, poke_user, getreg, peek_user, __FRAME_OFFSETS, FLAG_MASK
- Branch-heavy logic uses one or more `switch` statements.
- Functions generally validate inputs or machine state and then return translated status/results.

## Dependencies
- Direct includes: linux/mm.h, linux/sched.h, linux/errno.h, linux/regset.h, asm/ptrace.h, linux/uaccess.h, registers.h, asm/ptrace-abi.h

## Integration Points
- Integrates with User-Mode Linux x86 architecture support, especially ptrace, signals, TLS, VDSO, and host ABI glue.
- Notable local entry points or exported helpers include: putreg, poke_user, getreg, peek_user, __FRAME_OFFSETS, FLAG_MASK

## Risks
- ABI-facing logic here is sensitive to 32/64-bit layout assumptions and host/kernel register or TLS semantics.

## Test/Build Signals
- Primary signal is successful compilation/linking within the owning x86 subsystem.
