# Research: sources/linux/arch/sparc/kernel/ttable_32.S

## Purpose
This is the SPARC32 primary trap table. It defines the boot entry, hardware trap vectors, interrupt vectors, syscall traps, breakpoint/debug traps, and window overflow/underflow dispatch.

## Important APIs/Data Structures
- Global anchors: `_start`, `_stext`, `trapbase`, `end_traptable`.
- Key trap labels include `t_zero`, `t_tflt`, `t_dflt`, `t_wovf`, `t_wunf`, `t_linux`, `t_sbkpt`, `t_kgdb`, and `t_nmi`.
- Macros such as `TRAP_ENTRY`, `TRAP_ENTRY_INTERRUPT`, `WINDOW_SPILL`, `WINDOW_FILL`, `LINUX_SYSCALL_TRAP`, and `BAD_TRAP` generate the actual vector stubs.

## Control Flow
- Boot starts at `_start`/`t_zero` and branches to kernel startup.
- Each trap slot is a fixed vector entry that either jumps to a concrete handler or expands to a canned bad-trap stub.
- Interrupt levels 1-14 map to dedicated interrupt entry macros.
- Software trap space contains Linux syscalls, breakpoint traps, condition-code helpers, debugger hooks, and legacy compatibility traps.
- Under `CONFIG_SMP`, extra per-CPU trap tables are emitted after the main table for secondary CPUs.

## Dependencies
- Relies almost entirely on trap macros and externally defined C/assembly handlers such as `bad_instruction`, `mna_handler`, `do_watchpoint`, and window-management code.
- Requires architecture headers included transitively by the assembler environment that define the vector macros.

## Integration Points
- Window traps hand off to `wof.S` and `wuf.S`.
- Misalignment and exception vectors eventually reach C handlers in files like `unaligned_32.c`.
- Syscall and debugger traps connect to broader kernel entry code outside this subset.

## Risks
- Trap-slot ordering is architectural ABI; inserting or reordering entries would break hardware dispatch.
- Macro-generated stubs hide detail, so changes in shared trap macros can alter behavior across every entry at once.
- SMP alternate tables must stay layout-compatible with the primary table.

## Test/Build Signals
- This file is only meaningful in SPARC32 builds and depends on `_start` being the link entry.
- Link-time failures are likely if referenced handlers or trap macros move.
- The sheer number of `BAD_TRAP` placeholders is a signal that unimplemented vectors are intentionally fatal rather than silently ignored.

