# Research: sources/linux/arch/x86/include/asm/mem_encrypt.h

## Purpose
Defines the x86 memory-encryption interface, primarily for AMD SME, SEV, SEV-ES, and SNP boot-time setup and address-masking helpers.

## Important APIs/Data Structures
- `mem_encrypt_init()` and `mem_encrypt_setup_arch()` are the top-level architecture setup hooks.
- `sme_early_encrypt()`, `sme_early_decrypt()`, `sme_map_bootdata()`, `sme_encrypt_kernel()`, `sme_enable()`, and `mem_encrypt_free_decrypted_mem()` cover the early-boot lifecycle.
- `early_set_memory_decrypted()`, `early_set_memory_encrypted()`, and `early_set_mem_enc_dec_hypercall()` expose page-range conversion helpers.
- `sme_me_mask`, `sev_status`, `sme_get_me_mask()`, `__sme_pa()`, and `__sme_pa_nodebug()` define the state and address helpers used by encrypted page tables.

## Control Flow
- The real implementation only exists when `CONFIG_AMD_MEM_ENCRYPT` is enabled; otherwise most functions are explicit no-ops or return benign values.
- Boot flow is staged: early initialization discovers the mask, early encrypt/decrypt helpers prepare boot memory, and later hooks encrypt the kernel image and enable runtime support.
- The address macros intentionally OR the encryption mask into physical addresses destined for CR3/page-table use so encrypted PGD allocations work without extra special casing.

## Dependencies
- Depends on initialization support, confidential-computing platform helpers, low-level assembly helpers, and `struct boot_params`.
- The API is tightly coupled to AMD memory-encryption configuration and early x86 boot code.

## Integration Points
- Used by early page-table setup, boot decompression/relocation paths, confidential guest exception handling, and any code that needs the encrypted-address bit.
- The `__bss_decrypted` section marker integrates with linker script placement for data that must remain shared/decrypted.

## Risks
- Ordering is critical. Calling the wrong helper before page tables or hypercall support are ready can leave pages encrypted or decrypted incorrectly.
- Address helpers change CR3-visible addresses; using plain `__pa()` where `__sme_pa()` is required would break encrypted page-table handling.
- Confidential-VM features are highly config-dependent, so the many no-op fallbacks can mask missing functionality unless callers know the active build.

## Test/Build Signals
- Key build signals are `CONFIG_X86_MEM_ENCRYPT` and `CONFIG_AMD_MEM_ENCRYPT`.
- The presence of boot-only `__init` helpers and `sev_es_init_vc_handling()` indicates this header is primarily validated by early boot and confidential-guest bring-up paths.
