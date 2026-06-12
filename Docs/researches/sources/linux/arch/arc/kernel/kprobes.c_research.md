# Research: sources/linux/arch/arc/kernel/kprobes.c

## Purpose
Implements ARC kprobe placement, single-step emulation, nested-probe handling, and post-fault cleanup.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Probe installation replaces the target opcode with a trap, trap entry identifies the probe, temporarily restores the original instruction, computes next PCs with the disassembler, plants temporary single-step traps, and then rearms or unwinds state in post-handler and fault paths.

## Dependencies
- Includes: <linux/types.h>, <linux/kprobes.h>, <linux/slab.h>, <linux/module.h>, <linux/kdebug.h>, <linux/sched.h>, <linux/uaccess.h>, <asm/cacheflush.h>

## Integration Points
Connected to the generic kprobes core and depends heavily on `disasm.c`, cache flushing, and ARC trap conventions.

## Risks
This code mutates executable text at runtime and maintains nested state per CPU. Branch-delay and reentry cases are especially delicate.

## Test/Build Signals
Built with `CONFIG_KPROBES`; runtime correctness appears during dynamic instrumentation and fault injection.
