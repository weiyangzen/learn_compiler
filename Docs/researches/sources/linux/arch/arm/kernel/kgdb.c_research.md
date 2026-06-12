# Research: sources/linux/arch/arm/kernel/kgdb.c

## Purpose
Implements the ARM architecture backend for KGDB, including register marshaling, breakpoint insertion, undefined-instruction hooks, and die-notifier integration.

## Important APIs/Data Structures
Exports `dbg_get_reg`, `dbg_set_reg`, `sleeping_thread_to_gdb_regs`, `kgdb_arch_set_pc`, `kgdb_arch_handle_exception`, `kgdb_arch_init`, `kgdb_arch_exit`, `kgdb_arch_set_breakpoint`, and `kgdb_arch_remove_breakpoint`. Uses `dbg_reg_def[]`, `struct pt_regs`, `struct undef_hook`, and a notifier block.

## Control Flow
Register helpers map GDB register numbers to `pt_regs` offsets or zero-filled placeholders. `kgdb_arch_init()` registers a die notifier and four undefined-instruction hooks for ARM/Thumb runtime and compiled breakpoints. When traps occur, the hooks call `kgdb_handle_exception()`, and `kgdb_arch_handle_exception()` interprets resume/detach commands, including PC adjustment after compiled breakpoints. Breakpoint set/remove paths patch kernel text and preserve original instructions.

## Dependencies
Depends on KGDB core, undefined-instruction trap registration, text patching helpers, and no-fault memory copy primitives.

## Integration Points
Bridges ARM trap handling with the remote GDB stub, allowing breakpoints in ARM and Thumb code and state extraction from live or sleeping tasks.

## Risks
Breakpoint patching and PC adjustment must match the actual instruction size/ABI, or the debugger will loop or corrupt execution. The notifier path also runs in fragile exception contexts.

## Test/Build Signals
Successful GDB attach, breakpoint hit/resume, and register inspection are the practical runtime signals. Init failure comes from notifier registration problems.
