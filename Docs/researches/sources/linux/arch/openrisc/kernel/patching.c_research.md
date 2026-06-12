# Research: sources/linux/arch/openrisc/kernel/patching.c

## Purpose
Implements the actual OpenRISC instruction patching path, including temporary writable mappings and I-cache maintenance.

## Important APIs/Data Structures
- functions: `patch_unmap`, `__patch_insn_write`, `patch_insn_write`
- declarations: `DEFINE_RAW_SPINLOCK`
- data structures/types: `struct page`

## Control Flow
The patching path maps the target text writable, validates and writes the replacement instruction, flushes relevant caches, and then unmaps the temporary writable alias.

## Dependencies
- Direct includes: `linux/mm.h`, `linux/kernel.h`, `linux/spinlock.h`, `linux/uaccess.h`, `asm/insn-def.h`, `asm/cacheflush.h`, `asm/page.h`, `asm/fixmap.h`

## Integration Points
- Consumed by neighboring architecture code through entry points such as `patch_unmap`, `__patch_insn_write`, `patch_insn_write`.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
Runtime text modification is inherently risky because it temporarily changes executable memory and must keep I-cache and D-cache views coherent.

## Test/Build Signals
Useful signals are clean compilation with the surrounding architecture config enabled and runtime exercise of the subsystem paths this file implements.
