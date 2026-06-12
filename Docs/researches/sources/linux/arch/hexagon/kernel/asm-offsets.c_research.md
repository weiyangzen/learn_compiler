# Research: sources/linux/arch/hexagon/kernel/asm-offsets.c

## Purpose
This program generates compile-time numeric offsets and sizes that Hexagon assembly code needs in order to address C structures safely. It is the bridge between C layout definitions and assembly consumers such as trap entry, context switch, and linker script logic.

## Important APIs/Data Structures
The single entry point `main()` emits `DEFINE`, `OFFSET`, `COMMENT`, and `BLANK` records through the `<linux/kbuild.h>` machinery. It exports offsets for `struct pt_regs`, `struct thread_info`, `struct hexagon_switch_stack`, and `struct task_struct`, along with `_PAGE_SIZE`, `_PAGE_SHIFT`, `_THREAD_SIZE`, and `_KERNEL_STACK_SIZE`.

## Control Flow
Control flow is straightforward: `main()` emits groups of constants in sequence for page geometry, `pt_regs`, `thread_info`, switch-stack state, and task-thread metadata. Assembly files include the generated `asm-offsets.h`, so this source is effectively part of their build-time control path.

## Dependencies
It depends on `linux/sched.h`, `linux/interrupt.h`, `asm/ptrace.h`, and `asm/processor.h` for the layouts it reflects. Because it uses the generic Kbuild offset generator macros, it also depends on the standard generated-header pipeline.

## Integration Points
`kernel/head.S`, `kernel/vm_entry.S`, `kernel/vm_switch.S`, and `kernel/vmlinux.lds.S` all include `<asm/asm-offsets.h>`, making this file central to multiple low-level assembly paths. Changes in `registers.h` or task/thread structures propagate through this source before reaching assembly.

## Risks
Any mismatch between emitted offsets and assembly assumptions causes catastrophic low-level corruption: bad register saves, broken context switches, or wrong stack accesses. The file is especially sensitive to structure layout changes in `pt_regs` and `hexagon_switch_stack`.

## Test/Build Signals
Successful generation of `asm-offsets.h` is the direct build signal. Runtime failures from bad offsets usually appear early as boot crashes, impossible register dumps, or scheduler context-switch corruption.
