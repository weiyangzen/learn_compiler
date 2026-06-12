# Research: sources/linux/arch/x86/boot/compressed/sev.c

## Purpose
Owns SEV/SEV-ES/SNP enablement during compressed boot. It discovers guest capabilities, sets up or tears down the GHCB page, handles SNP page-state transitions, validates feature masks, finds the confidential-computing blob, and exports helper state to later boot phases.

## Important APIs/Data Structures
- `boot_ghcb_page`, `boot_ghcb`, `snp_vmpl`, `ghcb_version`, and `boot_svsm_caa_pa` hold early SEV/SNP communication state.
- `snp_set_page_private`, `snp_set_page_shared`, and `snp_accept_memory` wrap `__page_state_change` for SNP guests.
- `early_setup_ghcb`, `sev_es_shutdown_ghcb`, and `sev_es_check_ghcb_fault` manage the GHCB page lifecycle.
- `sev_enable` performs SEV capability detection, CC-blob-assisted SNP setup, GHCB negotiation, and final `sme_me_mask` initialization.
- `snp_check_features`, `sev_prep_identity_maps`, `sev_get_status`, and `early_is_sevsnp_guest` are exported to the rest of early boot.

## Control Flow
The file first includes `startup/sev-shared.c` so both compressed and later startup code share SNP CPUID, SVSM, and termination helpers. `sev_enable` optionally zeroes `cc_blob_address`, performs an initial CPU probe, tries `early_snp_init` from the CC blob, repeats capability checks against the SNP CPUID table, reads the SEV status MSR, negotiates GHCB protocol for SEV-ES, validates SNP hypervisor features, and finally sets the encryption mask. Separate helpers then use that state to register GHCB pages, change SNP page states, expose CC blob mappings to the uncompressed kernel, and detect post-decompression SNP/SVSM operation.

## Dependencies
Depends on `misc.h`, `sev.h`, the shared SEV startup fragment, boot params, EFI CC-blob lookup helpers, MSR/CPUID interfaces, and page-attribute helpers from the compressed x86_64 boot code.

## Integration Points
This is the compressed-stage bridge between firmware-provided CC metadata and both the decompressor (`misc.c`) and later startup code (`sev-startup.c`, `map_kernel.c`). It also feeds generic CoCo state via `sme_me_mask` and the CC blob address cached into `boot_params`.

## Risks
Much of the failure handling is intentionally fatal, because a mismatched GHCB protocol or unsupported SNP feature set means boot semantics are undefined. It also depends on data discovered through firmware/hypervisor contracts, so malformed CC blobs or spoofed CPUID/MSR state can abort boot.

## Test/Build Signals
Build signal is successful linkage when `CONFIG_AMD_MEM_ENCRYPT` is enabled and correct exclusion via inline stubs when it is not. Runtime signals include negotiated GHCB versioning, correct SNP feature acceptance, and successful handoff of the CC blob to later stages.
