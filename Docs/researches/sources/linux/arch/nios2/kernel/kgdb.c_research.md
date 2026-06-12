# Research: sources/linux/arch/nios2/kernel/kgdb.c

## Purpose
This translation unit implements KGDB register numbering, packet sizing, and architecture breakpoint glue for the Nios II port and binds architecture-specific conventions to generic kernel subsystems.

## Important APIs/Data Structures
- Primary callable routines include `dbg_set_reg`, `sleeping_thread_to_gdb_regs`, `kgdb_arch_set_pc`, `kgdb_arch_handle_exception`, `kgdb_breakpoint_c`, `kgdb_arch_init`.
- Static tables or dispatch arrays such as `dbg_reg_def` shape lookup or exception-routing behavior.
- The file is built around dependencies from `<linux/ptrace.h>`, `<linux/kgdb.h>`, `<linux/kdebug.h>`, `<linux/io.h>`.

## Control Flow
- The source is organized around `dbg_set_reg`, `sleeping_thread_to_gdb_regs`, `kgdb_arch_set_pc`, `kgdb_arch_handle_exception`, `kgdb_breakpoint_c`, `kgdb_arch_init`, which appear in the order callers or boot paths consume them.
- Control flow includes switch-based decoding of architecture causes, flags, or operation selectors.

## Dependencies
- Direct include dependencies are `<linux/ptrace.h>`, `<linux/kgdb.h>`, `<linux/kdebug.h>`, `<linux/io.h>`.

## Integration Points
- This file sits on the main Nios II control path and depends on the architecture headers under `sources/linux/arch/nios2/include/asm/` and `sources/linux/arch/nios2/include/uapi/asm/`.
- It is the runtime counterpart of `sources/linux/arch/nios2/include/asm/kgdb.h`.

## Risks
- This code sits on exception, syscall, or context-switch paths, so ABI drift or saved-register mistakes can break every user/kernel transition on the architecture.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Link-time visibility of routines like `dbg_set_reg`, `sleeping_thread_to_gdb_regs`, `kgdb_arch_set_pc`, `kgdb_arch_handle_exception`, `kgdb_breakpoint_c`, `kgdb_arch_init` is a direct build signal for this file.
- The practical verification path is that the architecture subtree builds cleanly and the surrounding subsystem behaves normally at boot or under basic kernel exercise.
