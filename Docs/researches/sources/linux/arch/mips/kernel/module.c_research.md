# Research: sources/linux/arch/mips/kernel/module.c

## Purpose
This file implements MIPS-specific module relocation and module-architecture cleanup logic. It applies ELF REL/RELA relocations, handles the MIPS HI16/LO16 carry-linked relocation pattern, registers module data-bus-error tables, and applies jump-label NOP fixups during module finalization.

## Important APIs/Data Structures
- `struct mips_hi16` records deferred HI16 relocations until a matching LO16 arrives.
- `reloc_handler()` dispatches relocation types to helpers such as `apply_r_mips_26()`, `apply_r_mips_hi16()`, `apply_r_mips_lo16()`, and `apply_r_mips_pc*()`.
- `__apply_relocate()`, `apply_relocate()`, and `apply_relocate_add()` are the main ELF relocation entry points.
- `dbe_list` and `dbe_lock` maintain a global list of module data-bus-error exception tables.

## Control Flow
- Module loading calls `apply_relocate()` or `apply_relocate_add()`, both of which funnel into `__apply_relocate()`.
- For each relocation entry, the code resolves the symbol, extracts the implicit or explicit addend, then applies the relocation through `reloc_handler()`.
- HI16 relocations are queued because their final value depends on a later LO16; `apply_r_mips_lo16()` resolves the whole chain and frees it.
- `module_finalize()` optionally applies jump-label NOPs and registers any `__dbe_table` section in the global DBE list; `module_arch_cleanup()` removes it again.

## Dependencies
- Depends on ELF/module loader interfaces from `<linux/moduleloader.h>` and relocation constants from `<linux/elf.h>`.
- Integrates with MIPS jump-label support via `jump_label_apply_nops()`.
- Uses generic exception-table search helpers for DBE table lookups.

## Integration Points
- This is the architecture-specific relocation backend used by the generic module loader on MIPS.
- DBE table registration allows later exception recovery code to search module-local fault fixups.

## Risks
- Relocation handling is correctness-critical; an overflow or malformed HI16/LO16 pair can produce executable corruption in loaded modules.
- REL versus RELA handling is split through abstracted parameters; mistakes there would only show on certain toolchain/module formats.

## Test/Build Signals
- Build-time signals include successful loading of modules that use PC-relative, 26-bit jump, HI16/LO16, and 64-bit relocations.
- Runtime validation should include module load/unload, jump-label users in modules, and DBE fixup lookup for module fault sites.
