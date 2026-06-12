# Research: sources/linux/arch/x86/mm/debug_pagetables.c

## Purpose
Implements the debugfs frontend for page-table dumping on x86, exposing kernel, current-task, and optional EFI/PTI user page-table views.

## Important APIs/Data Structures
- Local show handlers: `ptdump_show()`, `ptdump_curknl_show()`, optional `ptdump_curusr_show()`, and optional `ptdump_efi_show()`.
- Module lifecycle hooks: `pt_dump_debug_init()` and `pt_dump_debug_exit()`.
- Uses `DEFINE_SHOW_ATTRIBUTE()` to generate file operations and stores the debugfs directory in `dir`.

## Control Flow
- Each show handler checks the relevant `mm->pgd` and then delegates to `ptdump_walk_pgd_level_debugfs()`.
- Module init creates the `page_tables` debugfs directory and populates read-only files for each supported dump target.
- Module exit removes the directory tree recursively.

## Dependencies
- Includes `debugfs.h`, `efi.h`, `module.h`, `seq_file.h`, and `pgtable.h`.
- Depends on `ptdump_walk_pgd_level_debugfs()` from `dump_pagetables.c` and on `current->mm` / `efi_mm`.

## Integration Points
- Built only with `CONFIG_PTDUMP_DEBUGFS`.
- Provides the user-visible debugfs surface on top of the core page-table walker from `dump_pagetables.c`.

## Risks
- Debug-only code, but it exposes live page-table layout information; configuration must keep it appropriately permissioned.
- The current-task dump paths assume `current->mm` and `pgd` are valid when accessed.

## Test/Build Signals
- No file-local tests.
- Practical verification is that the debugfs files appear and produce output when `CONFIG_PTDUMP_DEBUGFS` is enabled.
