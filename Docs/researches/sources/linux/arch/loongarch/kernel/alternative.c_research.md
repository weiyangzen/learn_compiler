# Research: sources/linux/arch/loongarch/kernel/alternative.c

## Purpose
Applies LoongArch runtime instruction alternatives by patching text based on CPU capabilities and configured replacement records.

## Important APIs/Data Structures
Key types: `loongarch_instruction`, `alt_instr`. Key entry points: `recompute_jump`, `local_irq_save`, `local_irq_restore`, `wbflush`, `flush_icache_range`, `DPRINTK`, `DUMP_WORDS`, `copy_alt_insns`, `add_nops`, `text_poke_early`. Exported symbols: `alternatives_patched`.

## Control Flow
Main functions in this unit include `recompute_jump`, `local_irq_save`, `local_irq_restore`, `wbflush`, `flush_icache_range`, `DPRINTK`, `DUMP_WORDS`, `copy_alt_insns`, `add_nops`, `text_poke_early`. Runtime patching walks the alternative instruction table, checks feature predicates, copies replacement sequences or pads with NOPs, performs early text pokes with interrupts controlled, and flushes I-cache so execution sees the new instructions.

## Dependencies
Direct dependencies visible in this file include `linux/export.h`, `linux/mm.h`, `linux/module.h`, `asm/alternative.h`, `asm/cacheflush.h`, `asm/inst.h`, `asm/sections.h`.

## Integration Points
Integration is explicit through exported symbols `alternatives_patched`, which other kernel units can bind to directly. It integrates with runtime text patching/tracing infrastructure, so instruction encoding rules, cache flushes, and probe safety all matter.

## Risks
Runtime text patching is fragile: wrong instruction sizing, wrong branch reach calculations, or missing I-cache maintenance can crash the kernel immediately.

## Test/Build Signals
Useful signals are successful compile/link plus subsystem-specific runtime paths exercising the exported hooks.
