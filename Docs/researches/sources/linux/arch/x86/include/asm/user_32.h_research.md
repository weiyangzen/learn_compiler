# Research: sources/linux/arch/x86/include/asm/user_32.h

## Purpose
Defines the native 32-bit x86 `struct user` ABI, associated register formats, and the traditional core-file layout description used by ptrace and coredump consumers.

## Important APIs/Data Structures
Important exported types are `struct user_i387_struct`, `struct user_fxsr_struct`, `struct user_regs_struct`, and `struct user`. They describe classic x87 state, FXSR/SSE state, the user-visible 32-bit general-register layout, and the core-dump envelope including text/data/stack sizing, command name, debug registers, and FP-state pointer.

## Control Flow
This header is declarative, but its comments explain the serialization flow of a traditional core file: one-page `UPAGE` first, then task data, then stack pages. Ptrace and coredump code use the layouts here to place registers in the user-visible order rather than the kernel's internal `pt_regs` shape.

## Dependencies
It depends on `asm/page.h` and otherwise stands as a 32-bit x86 ABI contract. The explanatory comments assume traditional Linux core-dump behavior and GDB consumption.

## Integration Points
Native 32-bit ptrace, coredump generation, and user-space debuggers rely on these layouts. `asm/user.h` selects this header automatically on `CONFIG_X86_32`.

## Risks
The header explicitly preserves an old user-mode register layout even though kernel internal register structs differ, so any attempt to “simplify” by reusing kernel structs would be ABI-breaking. Pointer fields inside `struct user` also reflect user-visible addresses and must remain aligned with coredump tooling expectations.

## Test/Build Signals
The main signal is successful ptrace/core-dump interoperability with 32-bit tooling. Runtime validation includes correct register ordering in ptrace reads and usable native 32-bit core files in GDB.
