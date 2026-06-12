# Research: sources/linux/arch/arm/kernel/unwind.c

## Purpose
- Implements ARM EHABI-based stack unwinding for kernel and module text so stack traces and fault diagnostics can recover caller frames from unwind tables.

## Important APIs/Data Structures
- Key C entry points include __aeabi_unwind_cpp_pr0, __aeabi_unwind_cpp_pr1, __aeabi_unwind_cpp_pr2, unwind_get_byte, unwind_decode_uleb128, unwind_exec_insn, unwind_frame, unwind_table_del.
- Important file-local types include struct unwind_ctrl_block, enum regs, struct unwind_table, struct stackframe.
- Exports visible symbols such as EXPORT_SYMBOL(__aeabi_unwind_cpp_pr0);; EXPORT_SYMBOL(__aeabi_unwind_cpp_pr1);; EXPORT_SYMBOL(__aeabi_unwind_cpp_pr2);.

## Control Flow
- At runtime `unwind_find_idx()` selects the core-kernel or module unwind table, `search_index()` locates the nearest index entry with prel31 arithmetic, and `unwind_frame()` interprets compact unwind opcodes to synthesize the previous frame.

## Dependencies
- Direct dependencies include linux/kernel.h, linux/init.h, linux/export.h, linux/sched.h, linux/slab.h, linux/spinlock.h, linux/list.h, linux/module.h, asm/stacktrace.h, asm/traps.h, asm/unwind.h, reboot.h.

## Integration Points
- Integrates with `asm/unwind.h`, stacktrace consumers, module unwind-table registration, and linker-provided `__start_unwind_idx`/`__stop_unwind_idx` symbols.

## Risks
- Unwind correctness depends on linker-sorted EHABI tables and valid compact opcodes; corruption here breaks crash diagnostics and can mis-walk task or module stacks.

## Test/Build Signals
- Compile-time behavior depends on symbols such as CONFIG_THUMB2_KERNEL.
