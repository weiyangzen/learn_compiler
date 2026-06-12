# Research: sources/linux/arch/arm/kernel/module.c

## Purpose
This file implements ARM-specific kernel module relocation and finalization logic. Its main job is to apply ELF relocations to module text/data, patch architecture-specific references such as physical/virtual fixups and SMP alternatives, and register unwind metadata for loaded modules.

## Important APIs/data structures
- `module_init_section()` and `module_exit_section()`: classify ARM module sections that belong to init or exit lifetime handling.
- `apply_relocate()`: the core ARM ELF relocation walker for `Elf32_Rel` entries.
- `module_finalize()`: performs post-relocation architecture setup for unwind tables, `.pv_table`, and `.alt.smp.init`.
- `module_arch_cleanup()` and `module_arch_freeing_init()`: tear down unwind tables when a module or its init text is freed.
- `get_group_rem()`: helper for `CONFIG_ARM_HAS_GROUP_RELOCS` group relocation partitioning.
- `find_mod_section()`: scans section headers by name.
- Key structures: `Elf32_Ehdr`, `Elf32_Shdr`, `Elf32_Rel`, `Elf32_Sym`, `struct module`, `struct unwind_table`.

## Control flow
`apply_relocate()` iterates relocation records, validates symbol and relocation bounds, then dispatches by `ELF32_R_TYPE`. It handles absolute, relative, branch/call, MOVW/MOVT, PREL31, Thumb-2 branch/mov relocations, and optionally ARM group relocations. Branch relocations can route through `get_module_plt()` when `CONFIG_ARM_MODULE_PLTS` is enabled and the direct branch range is exceeded. Failures log detailed relocation context and return `-ENOEXEC`.

After relocation, `module_finalize()` registers `.ARM.exidx*` unwind sections against their corresponding text sections under `CONFIG_ARM_UNWIND`, optionally patches `.pv_table` entries via `fixup_pv_table()`, and either patches or rejects `.alt.smp.init` content depending on `is_smp()` and `CONFIG_SMP_ON_UP`.

Cleanup paths remove unwind tables either for the whole module or specifically for init unwind tables after init memory is discarded.

## Dependencies
- Linux module loader and ELF infrastructure from `<linux/module*.h>` and `<linux/elf.h>`.
- ARM opcode conversion helpers from `<asm/opcodes.h>`.
- Optional ARM unwind support from `<asm/unwind.h>`.
- SMP patching state from `<asm/smp_plat.h>`.
- External helpers: `get_module_plt()`, `fixup_pv_table()`, `fixup_smp()`, `unwind_table_add()`, `unwind_table_del()`.

## Integration points
- Runs in the generic module loader path for ARM builds.
- Connects loaded module unwind metadata into the ARM unwinder.
- Cooperates with ARM PLT support for out-of-range module calls.
- Consumes linker-produced sections such as `.ARM.exidx`, `.pv_table`, and `.alt.smp.init`.

## Risks
- Relocation handling is architecture-encoding-sensitive; mistakes can silently corrupt executable text.
- Range checks for ARM/Thumb branches and grouped relocations are critical. Incorrect PLT or range handling causes runtime crashes.
- Module unwind registration depends on correct text-to-exidx section pairing.
- SMP alternative patching can reject modules on UP kernels without `CONFIG_SMP_ON_UP`.

## Test/build signals
- Build-time behavior is heavily gated by `CONFIG_ARM_HAS_GROUP_RELOCS`, `CONFIG_THUMB2_KERNEL`, `CONFIG_ARM_MODULE_PLTS`, `CONFIG_ARM_UNWIND`, `CONFIG_ARM_PATCH_PHYS_VIRT`, `CONFIG_SMP_ON_UP`, and `CONFIG_SMP`.
- Good runtime signals include successful module insertion/removal, absence of `unknown relocation` or `out of range` errors in logs, and working stack unwinds through module code.
- Failures are surfaced through `pr_err()` with section, relocation, and symbol details, which makes dmesg inspection the primary validation path.
