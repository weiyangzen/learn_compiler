# Research: sources/linux/arch/x86/power/hibernate_64.c

## Purpose
This file builds the temporary 64-bit page tables used during hibernation resume, including a direct physical mapping and a temporary executable mapping for the image kernel restore entry.

## Important APIs/Data Structures
- `set_up_temporary_text_mapping()` creates the mapping for the restored kernel’s final entry point.
- `alloc_pgt_page()` is the allocator callback used by generic x86 mapping code.
- `set_up_temporary_mappings()` allocates the top PGD, builds the entry-point mapping, and reconstructs the direct mapping from `pfn_mapped[]`.
- `swsusp_arch_resume()` is the 64-bit C resume entry point.

## Control Flow
- Resume allocates a safe PGD, builds the minimal executable mapping for `restore_jump_address`, then rebuilds the direct mapping for each mapped PFN span using `kernel_ident_mapping_init()`.
- It stores the resulting PGD physical address in `temp_pgt`, relocates the assembly restore code, and then enters `restore_image()`.

## Dependencies
- Depends on x86-64 paging helpers, `nr_pfn_mapped` direct-map metadata, and the shared hibernation restore symbols.

## Integration Points
- Provides the 64-bit temporary paging setup for `hibernate_asm_64.S`.

## Risks
- The final mapping must precisely preserve the restored kernel’s expected virtual address for `restore_registers()`.
- Failure while rebuilding the direct map aborts resume before the point of no return.

## Test/Build Signals
- Built as `hibernate_64.o` under `CONFIG_HIBERNATION` on 64-bit builds.
