# Research: sources/linux/arch/x86/power/hibernate_asm_64.S

## Purpose
This assembly file implements the 64-bit low-level hibernation suspend/restore sequence, including the no-stack page-copy loop that rewrites the running kernel image from the saved hibernation image.

## Important APIs/Data Structures
- `swsusp_arch_suspend` saves register state into `saved_context` and records CR3 before calling `swsusp_save`.
- `restore_image` stages the restore target addresses, temporary CR3, CR4 features, and the page-buffer list before jumping to relocated restore code.
- `core_restore_code` switches to temporary page tables, flushes TLB state, copies pages through `restore_pblist`, and jumps to the restored kernel’s entry point.
- `restore_registers` restores CR3, PGE/TLB state, saved registers, GDT, and clears `in_suspend`.

## Control Flow
- Suspend is straightforward save-then-call behavior.
- Resume uses registers rather than stack storage to carry state into the relocated restore loop, then performs the in-place memory rewrite, and finally restores the architectural context from the restored kernel image.

## Dependencies
- Depends on the saved-context layout from `cpu.c`, common hibernation globals, and x86-64 architectural helpers like `mmu_cr4_features`.

## Integration Points
- Assembly counterpart to `hibernate_64.c`.

## Risks
- Any change to register assignment or saved-context offsets breaks resume.
- This code intentionally disables and reenables PGE while switching CR3 and must remain compatible with current x86-64 TLB semantics.

## Test/Build Signals
- Built as `hibernate_asm_64.o` under `CONFIG_HIBERNATION` on 64-bit builds.
