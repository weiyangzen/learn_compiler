# Research: sources/linux/arch/arm/kernel/hibernate.c

## Purpose
Implements ARM-specific suspend-to-disk save and resume mechanics, including no-save PFN filtering, snapshot entry, and restore via identity mappings.

## Important APIs/Data Structures
Exports `pfn_is_nosave`, `save_processor_state`, `restore_processor_state`, `swsusp_arch_suspend`, and `swsusp_arch_resume`. Uses `restore_pblist`, `idmap_pgd`, `cpu_resume`, `call_with_stack()`, and a static `resume_stack` in `__nosavedata`.

## Control Flow
Suspend disables FIQ and verifies only one CPU is online, then `swsusp_arch_suspend()` enters `cpu_suspend()` with `arch_save_image()`. That callback runs `swsusp_save()` and soft-restarts into the CPU resume path so the snapshot can later be written out. Resume switches to a temporary no-save stack, installs `idmap_pgd`, copies pages from the restore list back to original locations, and soft-restarts into `cpu_resume`.

## Dependencies
Depends on generic swsusp code, ARM identity-map support, suspend CPU helpers, reboot/soft-restart helpers, and linker symbols delimiting the no-save region.

## Integration Points
Bridges Linux hibernation core with ARM’s restart and MMU constraints, especially the need to restore overwritten page-table-backed memory from an identity-mapped context.

## Risks
This path manipulates CPU state, stack placement, and memory contents during restore. Any mistake can brick resume entirely or corrupt the restored image.

## Test/Build Signals
Successful suspend-to-disk and resume are the main runtime signals. The single-CPU `WARN_ON` and no-save PFN logic provide limited sanity checking.
