# Research: sources/linux/arch/arc/kernel/kgdb.c

## Purpose
Provides ARC register translation, breakpoint, and single-step support for kgdb.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
It maps between ARC `pt_regs`/callee registers and GDB register arrays, plants breakpoints, uses the disassembler to choose single-step trap points, and routes debugger commands through `kgdb_arch_handle_exception()`.

## Dependencies
- Includes: <linux/kgdb.h>, <linux/sched.h>, <linux/sched/task_stack.h>, <asm/disasm.h>, <asm/cacheflush.h>

## Integration Points
Hooks into the generic kgdb core and depends on disassembler and cache-flush support.

## Risks
Single-step logic is invasive because it rewrites live instructions. Register translation must also stay synchronized with `pt_regs` layout and breakpoint trap conventions.

## Test/Build Signals
Only built with `CONFIG_KGDB`; validated by debugger attach, continue, and step flows.
