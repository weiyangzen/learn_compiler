# Research: sources/linux/arch/x86/boot/startup/map_kernel.c

## Purpose
Constructs the earliest x86_64 kernel mappings used after the compressed image hands off but before the full MM subsystem exists. It also coordinates SME post-processing on those provisional mappings.

## Important APIs/Data Structures
- `check_la57_support` inspects CR4 to publish active 5-level paging geometry to generic page-table helpers.
- `sme_postprocess_startup` runs `sme_encrypt_kernel` and converts the `.bss..decrypted` region to shared/decrypted mappings when SME is active.
- `__startup_64` is the exported position-independent entry that fixes up kernel page tables, builds the identity map for switchover, and returns the SME mask contribution for CR3.

## Control Flow
The startup path first decides whether LA57 is active and updates shared paging-geometry globals. `__startup_64` then computes the runtime load delta, fixes up the prelinked page tables, allocates early identity-map tables from `early_dynamic_pgts`, maps the currently executing physical region with large PMD entries, invalidates high-map entries outside the actual kernel image, and finally hands the resulting kernel PMD array to `sme_postprocess_startup`. That helper encrypts the kernel in place when appropriate and adjusts decrypted sections to match page-table attributes.

## Dependencies
Depends on early page-table arrays, generic page macros, SEV/SME helpers, and the shared paging-geometry variables from the compressed boot stage.

## Integration Points
This is a key bridge between the decompressor’s placement decisions and the uncompressed kernel’s first address-space view. It cooperates closely with `sme.c`, `gdt_idt.c`, and the decompressor-side `pgtable_64.c` state.

## Risks
Errors here directly corrupt the initial address space and can fail before any robust exception handling exists. The code also deliberately writes provisional mappings beyond the current image and then relies on cleanup logic, so subtle offset mistakes are dangerous.

## Test/Build Signals
Build signal is successful startup-object linkage with position-independent assumptions intact. Runtime signal is a stable switch from identity mapping into the kernel virtual mapping, including correct SME handling.
