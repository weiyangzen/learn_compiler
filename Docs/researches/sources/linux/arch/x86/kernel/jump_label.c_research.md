# Research: sources/linux/arch/x86/kernel/jump_label.c

## Purpose
This file implements x86-specific static key and jump label patching. It decodes jump-label sites, verifies that the current text matches the expected instruction form, and applies NOP-to-JMP or JMP-to-NOP transitions either immediately or through batched text poking.

## Important APIs/data structures
- `arch_jump_entry_size(struct jump_entry *entry)`: decodes the site and returns whether it uses 2-byte or 5-byte branch encoding.
- `struct jump_label_patch`: bundles replacement bytes and instruction size.
- `__jump_label_patch()`: derives the expected/original bytes and replacement bytes for a site and transition type.
- `arch_jump_label_transform()`: public immediate patching entry point.
- `arch_jump_label_transform_queue()` / `arch_jump_label_transform_apply()`: batched patching interface built on `smp_text_poke_batch_*`.

## Control flow
For a given `jump_entry`, the code decodes the current instruction to determine whether the site uses an 8-bit or 32-bit jump form. `__jump_label_patch()` then synthesizes the target JMP bytes, chooses the correct NOP pattern, and validates that the current text matches the expected pre-transition state. Initialization-time patching uses `text_poke_early()` while the kernel is still booting and text is writable. Runtime patching is serialized under `text_mutex` and uses `smp_text_poke_single()` or the batch queue/finish APIs.

## Dependencies
- `insn_decode_kernel()` for instruction decoding.
- x86 text patching helpers such as `text_poke_early()`, `smp_text_poke_single()`, and batched text poke APIs.
- `text_mutex` for serialization.
- `x86_nops[]` and instruction-generation helpers from `asm/text-patching.h`.

## Integration points
- Called by the generic jump label/static key core through x86 arch hooks.
- Shares the same text patching infrastructure used by alternatives, kprobes, and module relocation updates.
- Must coexist with runtime code modifiers, so its validation is defensive.

## Risks
- If the current bytes do not match the expected NOP or JMP form, the code calls `BUG()` after logging a critical message, treating mismatch as kernel text corruption.
- Runtime batching still takes `text_mutex` per queued site, so higher-level callers must sequence batches carefully.
- The implementation assumes only 2-byte and 5-byte encodings appear at jump label sites.

## Test/build signals
- Build-time coverage comes from x86 jump-label enabled kernels.
- Runtime validation is indirect: static key feature toggles should patch successfully without `pr_crit` or `BUG()`.
- Boot-time fallback to non-batching mode occurs automatically when `system_state == SYSTEM_BOOTING`.
