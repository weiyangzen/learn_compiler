# Research: sources/linux/arch/arm/kernel/patch.c

## Purpose
This file implements low-level ARM text patching. It safely rewrites kernel or module instructions at runtime, handling page remapping, instruction encoding differences, cache maintenance, and stop-machine synchronization.

## Important APIs/data structures
- `__patch_text_real(void *addr, unsigned int insn, bool remap)`: performs the actual write and cache maintenance.
- `patch_text(void *addr, unsigned int insn)`: public synchronized patch entry point.
- `patch_map()` / `patch_unmap()`: temporarily map read-only text via fixmap when strict RWX protections require it.
- `struct patch`: small carrier for stop-machine callback arguments.

## Control flow
On MMU builds, `patch_map()` decides whether the target is core kernel text or module text and whether strict RWX is active. If so, it maps the backing page through `FIX_TEXT_POKE*` slots under `patch_lock`.

`__patch_text_real()` writes either a 16-bit Thumb instruction, a split 32-bit Thumb instruction, or a 32-bit ARM/Thumb32 instruction, including the special case where a split Thumb-2 instruction crosses a page boundary and needs two temporary mappings. After writing, it flushes the remapped kernel vmap range if needed and always flushes the I-cache over the target instruction bytes.

`patch_text()` wraps the write in `stop_machine_cpuslocked()`, so all CPUs are quiesced while instruction text is modified.

## Dependencies
- ARM text and opcode helpers from `<asm/opcodes.h>` and `<asm/text-patching.h>`.
- Fixmap infrastructure from `<asm/fixmap.h>`.
- Cache maintenance from `<asm/cacheflush.h>`.
- Global CPU stop coordination from `<linux/stop_machine.h>`.

## Integration points
- Supports runtime alternatives, kprobes-style patching, and other ARM instruction rewriting users.
- Works with strict kernel/module RWX configurations and Thumb-2 kernels.

## Risks
- Runtime text patching is highly sensitive to encoding width, page boundaries, and cache coherency.
- Incorrect page remap decisions can fault on protected text or write stale aliases.
- Split Thumb-2 writes across pages are a particularly fragile path.

## Test/build signals
- Config-sensitive behavior depends on `CONFIG_MMU`, `CONFIG_STRICT_KERNEL_RWX`, `CONFIG_STRICT_MODULE_RWX`, and `CONFIG_THUMB2_KERNEL`.
- Validation signals are indirect: alternatives/kprobes/live patch-style users must function without instruction aborts, stale execution, or cache coherency bugs.
