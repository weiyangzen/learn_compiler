# Research: sources/linux/arch/x86/power/hibernate_32.c

## Purpose
This file builds temporary 32-bit page tables needed to resume from hibernation and transfer execution safely back into the restored kernel image.

## Important APIs/Data Structures
- `resume_pg_dir` is the temporary resume page-directory pointer.
- `resume_one_md_table_init()` and `resume_one_page_table_init()` allocate safe-page middle/page tables.
- `resume_physical_mapping_init()` rebuilds a direct mapping of low physical memory at `PAGE_OFFSET`.
- `set_up_temporary_text_mapping()` maps the image kernel’s restore entry executable at its original virtual address.
- `swsusp_arch_resume()` is the bitness-specific C entry point for resume.

## Control Flow
- Resume allocates a safe page for the PGD, initializes the first level if needed, maps the image kernel entry point, then constructs a direct mapping for low memory using large pages when possible.
- It stores the physical address of the temporary page tables in `temp_pgt`, relocates the restore code, and finally calls `restore_image()`, after which no recovery is possible.

## Dependencies
- Depends on `get_safe_page()`, x86 page-table helpers, low-memory PFN information, and common restore variables from `hibernate.c`.

## Integration Points
- Supplies the 32-bit temporary paging environment consumed by `hibernate_asm_32.S`.

## Risks
- This code runs in the narrow pre-restore window; allocation failure is one of the few recoverable errors.
- Mapping mistakes would cause the final jump or page-copy loop to execute with invalid translations.

## Test/Build Signals
- Built as `hibernate_32.o` under `CONFIG_HIBERNATION` on 32-bit builds.
