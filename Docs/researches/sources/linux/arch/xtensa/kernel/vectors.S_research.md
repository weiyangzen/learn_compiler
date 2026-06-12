# Research: sources/linux/arch/xtensa/kernel/vectors.S

**Purpose**
Contains the Xtensa exception and interrupt vector assembly, including user/kernel/double-exception entry, debug entry, per-level interrupts, and register-window overflow/underflow handlers.

**Important APIs/Data Structures**
- Entry labels such as `_UserExceptionVector`, `_KernelExceptionVector`, `_DoubleExceptionVector`, `_DebugInterruptVector`, and `_LevelNInterruptVector`.
- Window maintenance stubs `_WindowOverflow4/8/12` and `_WindowUnderflow4/8/12`.
- Helper label `window_overflow_restore_a0_fixup` and simulated vector path `_SimulateUserKernelVectorException`.

**Control Flow**
Hardware vectors enter here first. The code saves minimal machine state, distinguishes user/kernel/double-exception context, consults the per-CPU exception tables configured by `trap_init()`, and branches to fast or default handlers. Separate paths spill/fill register windows on overflow/underflow and keep special double-exception recovery cases from corrupting saved state.

**Dependencies**
- Xtensa assembler macros, ptrace offsets, current-thread layout, processor/page definitions, and vector constants.
- Per-CPU exception/debug tables and C handlers established by `kernel/traps.c`.

**Integration Points**
- Placement and section names are matched by `vmlinux.lds.S` and by reservation logic in `kernel/setup.c`.
- Trap semantics here must align with C-side expectations in `kernel/traps.c`, `kernel/signal.c`, and low-level syscall/entry paths.

**Risks**
- This is architecture-critical assembly: a small save/restore mistake can corrupt every exception return path.
- Double-exception and window-overflow logic are especially brittle because they run under partially broken state.
- Section or symbol renames can silently break linker-script placement and reserved-memory accounting.

**Test/Build Signals**
- Build signal: assembled into named vector sections and gated by ABI/window/config macros such as `SUPPORT_WINDOWED` and interrupt-level constants.
- Runtime signal: failures manifest as boot-time traps, unrecoverable exception loops, or impossible register dumps rather than friendly logs.
