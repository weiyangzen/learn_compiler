# Research: sources/linux/arch/loongarch/kernel/jump_label.c

## Purpose
Implements LoongArch static-branch instruction rewriting for jump labels and flushes instruction cache after patch application.

## Important APIs/Data Structures
Key types: `jump_entry`, `jump_label_type`. Key entry points: `larch_insn_write`, `flush_icache_all`.

## Control Flow
Main functions in this unit include `larch_insn_write`, `flush_icache_all`. A queued transform picks either a generated branch or a NOP for each jump-label site, writes the instruction, and then a separate apply step flushes the entire instruction cache.

## Dependencies
Direct dependencies visible in this file include `linux/kernel.h`, `linux/jump_label.h`, `asm/cacheflush.h`, `asm/inst.h`.

## Integration Points
It integrates with runtime text patching/tracing infrastructure, so instruction encoding rules, cache flushes, and probe safety all matter.

## Risks
Runtime text patching is fragile: wrong instruction sizing, wrong branch reach calculations, or missing I-cache maintenance can crash the kernel immediately.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks.
