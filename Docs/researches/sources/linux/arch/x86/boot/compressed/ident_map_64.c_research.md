# Research: sources/linux/arch/x86/boot/compressed/ident_map_64.c

## Purpose
This file manages dynamic identity mappings during 64-bit compressed boot. It allocates or extends page tables, maps the decompressor, boot parameters, command line, and setup data, and services early page faults by faulting in missing 2 MiB regions.

## Important APIs/Data Structures
- Public APIs: `kernel_add_identity_map()`, `initialize_identity_maps()`, `set_page_decrypted()`, `set_page_encrypted()`, `set_page_non_present()`, `do_boot_page_fault()`, and `do_boot_nmi_trap()`.
- Key structures: `struct alloc_pgt_data` and runtime `struct x86_mapping_info mapping_info`.
- Important globals: `pgt_data`, `top_level_pgt`, and `physical_mask`.
- Internal helpers: `alloc_pgt_page()`, `split_large_pmd()`, `clflush_page()`, `set_clr_page_flags()`, and `do_pf_error()`.

## Control Flow
- `initialize_identity_maps()` initializes the page-table allocation buffer, decides whether to append to an existing boot page table or build a new top-level one, maps the decompressor image, `boot_params`, command line, and setup-data chain, lets SEV prepare identity maps, loads CR3, and then performs SNP feature checks.
- `kernel_add_identity_map()` rounds to 2 MiB and delegates the actual mapping work to `kernel_ident_mapping_init()` from the included generic identity-map code.
- `set_clr_page_flags()` ensures a PTE-level mapping exists for a target page, optionally splits a large PMD, flushes cache lines for encryption changes, updates the PTE, updates SNP RMP state when needed, and reloads CR3.
- `do_boot_page_fault()` validates the fault, rejects unexpected or GHCB faults, and lazily identity-maps the surrounding 2 MiB region.

## Dependencies
- Depends on `error.h`, `misc.h`, x86 page-table headers, trap definitions, and the included generic `../../mm/ident_map.c`.
- Interacts with SEV/SNP globals and helpers such as `sme_me_mask`, `sev_prep_identity_maps()`, `sev_es_check_ghcb_fault()`, `snp_set_page_shared()`, and `snp_set_page_private()`.

## Integration Points
- `head_64.S` calls `initialize_identity_maps()` after installing stage-2 IDT handlers.
- `idt_64.c` installs the page-fault and NMI handlers that enter `do_boot_page_fault()` and `do_boot_nmi_trap()`.
- Encryption-related boot code depends on the page attribute toggling helpers here.

## Risks
- This file operates in a partially initialized memory-management environment, so ordering is critical.
- Page-attribute changes for encrypted guests require synchronized cache, TLB, and RMP state transitions; mistakes can be fatal and hard to diagnose.
- The file includes generic mapping code with local macro overrides, so context changes in the included file can have local consequences.

## Test/Build Signals
- Build signal is successful linking on `CONFIG_X86_64`.
- Runtime validation includes successful decompressor execution when faulting in new regions, correct command-line/boot-parameter accessibility in the uncompressed kernel, and correct behavior on SEV/SNP guests.
