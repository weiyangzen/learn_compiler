# Research: sources/linux/arch/powerpc/lib/code-patching.c

## Purpose
This file implements runtime instruction and data patching for PowerPC kernel text and modules. It is the core backend used by feature fixups, branch rewriting, and other text-poke style mechanisms.

## Important APIs/Data Structures
Key public APIs are `raw_patch_instruction()`, `patch_instruction()`, `patch_uint()`, `patch_ulong()`, `patch_instructions()`, `patch_branch()`, `is_conditional_branch()`, `create_cond_branch()`, `branch_target()`, and `translate_branch()`. The central private state is the per-CPU `struct patch_context`, which stores either a temporary `vm_struct` mapping or a temporary `mm_struct`, plus patch address and PTE state.

## Control Flow
The lowest layer, `__patch_mem()`, writes a 32-bit or 64-bit value and flushes data/instruction caches. Higher layers decide whether strict RWX is active, whether text poking has been initialized, and whether patching must use a temporary radix-MM context. Single-instruction patching routes through `patch_mem()`. Multi-instruction patching splits work per page in `patch_instructions()`, remaps the target page, copies or repeats instructions, and flushes icache. Branch helpers decode existing branches, compute targets, and re-encode branches relative to a new destination.

## Dependencies
It depends on PowerPC MMU/TLB internals, `asm/text-patching.h`, `asm/inst.h`, kernel vmalloc/module address helpers, CPU hotplug, jump labels, and kprobe constraints.

## Integration Points
`feature-fixups.c` relies on these patch primitives for boot-time and runtime alternative selection. Static keys, branch fixups, and module text patching all route through this file.

## Risks
This code is concurrency- and MMU-sensitive. Wrong TLB ordering, PTE lifetime bugs, or mis-encoding of prefixed instructions would corrupt executable text. It also intentionally disables common instrumentation, which means failures may be hard to diagnose.

## Test/Build Signals
The makefile removes stack protector and ftrace flags, disables KASAN/KCSAN, and optionally builds `test-code-patching.o` under `CONFIG_CODE_PATCHING_SELFTEST`. `poking_init()` is an explicit boot-time activation path, and many patching entry points are marked `NOKPROBE_SYMBOL`.
