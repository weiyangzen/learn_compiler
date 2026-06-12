# Research: sources/linux/arch/mips/kernel/jump_label.c

## Purpose
This file implements MIPS architecture support for static keys / jump labels. It rewrites the site instruction between a no-op and an architecture-appropriate jump encoding so branch prediction and disabled fast paths stay cheap.

## Important APIs/Data Structures
- `arch_jump_label_transform()` is the core text-rewrite routine.
- The ISA-dependent constants `J_ISA_BIT`, `J_RANGE_SHIFT`, `J_RANGE_MASK`, and `J_ALIGN_MASK` encode standard versus microMIPS jump constraints.
- `jump_label_apply_nops()` post-processes module jump-label entries.

## Control Flow
- For `JUMP_LABEL_JMP`, `arch_jump_label_transform()` chooses either an R6 compact branch encoding or a normal jump encoding depending on ISA and config.
- For `JUMP_LABEL_NOP`, it writes a zero instruction.
- The routine locks `text_mutex`, writes the instruction in word or halfword form depending on microMIPS, flushes icache, and unlocks.
- When a module loads, `jump_label_apply_nops()` iterates its entries and explicitly writes NOPs for static-branch sites initialized in the disabled state.

## Dependencies
- Uses `union mips_instruction` encodings from `<asm/inst.h>`.
- Depends on generic jump label metadata from `<linux/jump_label.h>` and on `text_mutex` / icache flushing support.

## Integration Points
- Called by the generic static key machinery and by MIPS module finalization.
- Module integration is explicit through `module.c`'s `jump_label_apply_nops(me)` call.

## Risks
- Wrong range or alignment handling would patch invalid control-flow instructions into live text.
- microMIPS requires halfword writes preserving ISA mode, which makes the encoding path more fragile than a plain 32-bit store.

## Test/Build Signals
- Build coverage depends on jump-label-enabled kernels and module support.
- Runtime validation is successful static-key enable/disable transitions in both core kernel text and module text without icache or branch-target corruption.
