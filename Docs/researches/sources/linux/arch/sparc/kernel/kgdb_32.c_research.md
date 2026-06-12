# Research: sources/linux/arch/sparc/kernel/kgdb_32.c

## Purpose
Provides KGDB architecture support for 32-bit SPARC. It translates between SPARC register frames and GDB’s register layout, handles debugger continue/detach commands, and routes trap-time breakpoints into the KGDB core.

## Important APIs/Data Structures
- Register conversion helpers: `pt_regs_to_gdb_regs()`, `sleeping_thread_to_gdb_regs()`, and `gdb_regs_to_pt_regs()`.
- Trap/control helpers: `kgdb_arch_handle_exception()`, `kgdb_trap()`, `kgdb_arch_set_pc()`.
- `arch_kgdb_ops` defines the SPARC breakpoint instruction bytes (`ta 0x7d`).
- Uses `struct pt_regs`, `struct reg_window32`, and thread-info saved kernel state.

## Control Flow
- Conversion helpers map global/out/local/in registers plus control registers between SPARC frame storage and the flat GDB register array.
- `gdb_regs_to_pt_regs()` preserves the live CWP bits when updating `%psr`, avoiding register-window corruption.
- `kgdb_arch_handle_exception()` handles `c`, `D`, and `k` remote commands, optionally updating PC/NPC and stepping over the in-place breakpoint instruction.
- `kgdb_trap()` defers user-mode traps back to normal hardware interrupt handling, but in kernel mode flushes windows, disables interrupts, and calls `kgdb_handle_exception()`.

## Dependencies
- Uses the generic KGDB core and SPARC trap/IRQ helpers from `entry.h` and `kernel.h`.
- Depends on trap-table symbol `trapbase` and the SPARC32 register-window/frame layout.

## Integration Points
- Hooks SPARC32 trap handling into the generic KGDB remote-debugger protocol.
- Shares the `arch_kgdb_breakpoint` instruction with the low-level assembly entry code.

## Risks
- Register-window semantics make debugger register writes tricky; the file explicitly preserves CWP to avoid breakage.
- `kgdb_trap()` only debugs kernel-mode traps; user-mode trap handling is intentionally delegated elsewhere.

## Test/Build Signals
- Build signal is successful registration of `arch_kgdb_ops` under KGDB-enabled builds.
- Runtime signals include working breakpoint trapping, correct register display/modification from GDB, and safe continue/detach behavior around the trap instruction.
