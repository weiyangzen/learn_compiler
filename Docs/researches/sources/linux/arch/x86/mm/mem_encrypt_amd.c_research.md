# Research: sources/linux/arch/x86/mm/mem_encrypt_amd.c

## Purpose
Implements AMD-specific SME/SEV/SEV-SNP memory-encryption mechanics: early in-place encrypt/decrypt, boot-data remapping, page-table encryption-bit transitions, SNP RMP coordination, hypercall notifications, and architecture setup for encrypted guests.

## Important APIs/data structures
- Early globals in `.data`: `sme_me_mask`, `sev_status`, `sev_check_data`.
- Early content transformation: `sme_early_encrypt()`, `sme_early_decrypt()`, backed by `__sme_early_enc_dec()` and `snp_memcpy()`.
- Boot-data mapping helpers: `sme_unmap_bootdata()`, `sme_map_bootdata()`.
- Page-table encryption transitions: `prepare_pte_enc()`, `set_pte_enc_mask()`, `early_set_memory_{encrypted,decrypted}()`, `early_set_mem_enc_dec_hypercall()`.
- Guest callbacks: `amd_enc_status_change_prepare()`, `amd_enc_status_change_finish()`, `amd_enc_tlb_flush_required()`, `amd_enc_cache_flush_required()`.
- Setup/cleanup: `sme_early_init()`, `mem_encrypt_free_decrypted_mem()`.

## Control flow
Early boot uses `__sme_early_enc_dec()` to transform page contents in place by mapping the same physical memory with encrypted and decrypted attributes, copying through `sme_early_buffer`, and using SNP-specific RMP shared/private flips when necessary. `sme_map_bootdata()` / `sme_unmap_bootdata()` temporarily install or remove decrypted mappings for real-mode boot data and command line.

For page-table attribute changes, `prepare_pte_enc()` inspects the current leaf level, computes the new protected bits, and flushes cache lines. `early_set_memory_enc_dec()` walks the target virtual range, directly flips encryption for fully covered leaf mappings, or first forces direct-map splitting through `kernel_physical_mapping_change()` when only part of a huge mapping is changing. It finishes with a full TLB flush and optional hypercall notifications.

`sme_early_init()` turns on encryption-aware early PMD/PTE flags, updates the protection map, installs confidential-computing callbacks in `x86_platform.guest`, and applies mode-specific boot restrictions such as disabling parallel bringup under SEV-ES, disabling IA32 emulation under SEV, and overriding ROM/MP-table probing under SEV-SNP.

## Dependencies
- AMD CC platform state and SNP helpers (`early_snp_set_memory_*`, `snp_set_memory_*`, `snp_kexec_*`, `snp_dmi_setup`).
- Early memremap and direct-map manipulation from x86 MM init.
- Cache/TLB flush primitives, page-table walkers, and optional paravirt notification path (`notify_page_enc_status_changed()`).

## Integration points
- Supplies AMD-specific confidential-computing behavior under the generic x86 memory-encryption umbrella.
- Couples closely to `ioremap.c` early remap policy and `mem_encrypt.c` high-level setup.
- Affects CPU bringup, IA32 syscall compatibility, firmware probing, and release of decrypted `.bss` init ranges.

## Risks
- Encryption-bit transitions must coordinate page-table state, cache state, TLB state, and SNP RMP state in the correct order; mistakes can crash immediately or silently corrupt data.
- The hugepage-splitting path depends on direct-map mutation helpers and full TLB flushing; partial conversions are particularly fragile.
- Boot restrictions encoded here are security-critical for SEV/SEV-SNP guests, not mere optimizations.

## Test/build signals
- Config/build sensitivity includes AMD memory encryption, paravirt, and SNP-related support.
- Runtime signals include correct encrypted-guest boot, successful early memory conversions, absence of warnings in decrypted-memory free path, and expected restrictions such as disabled parallel bringup under SEV-ES.
