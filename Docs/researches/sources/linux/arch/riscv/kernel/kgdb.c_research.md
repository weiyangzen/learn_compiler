# Research: sources/linux/arch/riscv/kernel/kgdb.c

## Purpose
Implements the RISC-V architecture backend for KGDB, including register encoding, software single-step emulation, trap classification, and notifier integration.

## Important APIs/Data Structures
- Single-step state: `stepped_address`, `stepped_opcode`.
- Instruction decode helpers: `decode_register_index*()`, `get_step_address()`.
- Breakpoint flow: `do_single_step()`, `undo_single_step()`, `arch_kgdb_breakpoint()`.
- Register descriptions: `dbg_reg_def[]`, `dbg_get_reg()`, `dbg_set_reg()`, `sleeping_thread_to_gdb_regs()`.
- Exception handling: `kgdb_arch_handle_exception()`, `kgdb_riscv_notify()`, `kgdb_arch_init()`, `kgdb_arch_exit()`.
- Architecture descriptor `arch_kgdb_ops`.

## Control Flow
When a trap hits, the die notifier ignores user-mode traps and non-KGDB trap cases. Otherwise it disables local IRQs and hands control to the generic KGDB core. For single-step requests, `kgdb_arch_handle_exception()` computes the next PC by decoding the current instruction, patches a temporary breakpoint at that target, flushes icache, and marks the stepping CPU. On the next trap, `undo_single_step()` restores the original instruction before higher-level handling proceeds. Register accessors map `pt_regs` and sleeping task state into GDB’s register layout.

## Dependencies
Depends on generic KGDB core APIs, instruction decode helpers, icache flush helpers, die notifier infrastructure, and `pt_regs` layout.

## Integration Points
Hooks into the architecture trap stream through `register_die_notifier()`. It shares break instruction semantics with trap handling and must track compressed-instruction support to choose the correct trap opcode length.

## Risks
- Software single-step emulation is decode-heavy and must correctly predict compressed and standard branch/jump behavior.
- Incorrect breakpoint restoration or address prediction can corrupt live kernel text or misdirect execution.

## Test/Build Signals
- `CONFIG_RISCV_ISA_C` changes breakpoint opcode size.
- Runtime signals include successful GDB register reads/writes, continue/step commands, and proper qXfer target XML responses.
