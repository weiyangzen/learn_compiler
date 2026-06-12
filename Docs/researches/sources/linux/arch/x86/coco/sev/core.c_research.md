# Research: sources/linux/arch/x86/coco/sev/core.c

## Purpose
This is the main SEV/SEV-ES/SNP runtime implementation file for x86 guests. It owns GHCB boot/runtime setup, SNP page-state transitions, AP bringup via VMGEXIT, kexec cleanup, Secure AVIC helpers, SNP guest-request messaging, and Secure TSC initialization. It is effectively the policy and orchestration layer above lower-level GHCB/#VC helpers.

## Important APIs/Data Structures
- Global state: `sev_hv_features`, `sev_secrets_pa`, `snp_vmpl`, `ghcb_version`, `boot_ghcb`, per-CPU `runtime_data` and `sev_vmsa`.
- SNP memory APIs: `snp_set_memory_shared()`, `snp_set_memory_private()`, `snp_accept_memory()`.
- AP/VMSA APIs: `sev_es_setup_ap_jump_table()`, `snp_set_wakeup_secondary_cpu()`, `wakeup_cpu_via_vmgexit()`.
- GHCB lifecycle: `setup_ghcb()`, `sev_es_init_vc_handling()`, `sev_es_efi_map_ghcbs_cas()`.
- Guest messaging: `snp_msg_alloc()`, `snp_msg_init()`, `snp_send_guest_request()`, `snp_issue_guest_request()`.
- Key structures include `snp_psc_desc`, `psc_entry`, `sev_es_runtime_data`, `sev_es_save_area`, `snp_msg_desc`, `snp_guest_req`, and `snp_secrets_page`.

## Control Flow
Early boot negotiates SNP/GHCB capability, allocates per-CPU runtime data, optionally allocates SVSM CA pages, and switches the initial #VC path to the runtime handler. Page conversions build `snp_psc_desc` batches, optionally run `pvalidate`, invoke `SVM_VMGEXIT_PSC`, then validate/evict caches on private transitions. AP startup builds a fresh VMSA, marks it as VMSA either through SVSM or `rmpadjust()`, and triggers `SVM_VMGEXIT_AP_CREATE`. Guest request flow encrypts payloads with AES-GCM, issues GHCB guest-request exits, advances sequence numbers carefully, and disables VMPCK on error to avoid IV reuse. Kexec flow stops conversions, destroys AP VMSAs, and converts shared mappings back to private.

## Dependencies
- Internal SEV helpers from `internal.h`, `vc-shared.c`, and `vc-handle.c`.
- Kernel memory-management APIs such as `set_memory_*()`, memblock, page tables, TLB flushes, and `ioremap_encrypted()`.
- SEV/SNP firmware and GHCB ABI types from `asm/sev.h`, `linux/psp-sev.h`, and `uapi/linux/sev-guest.h`.
- AES-GCM support via `crypto/gcm.h` and `aesgcm_*()` for guest request encryption.
- SMP/APIC/real-mode boot infrastructure for AP launch and hotplug.

## Integration Points
- Exports guest messaging and SVSM-facing helpers to the `sev-guest` and `tpm-svsm` device users.
- Hooks `x86_platform` calibration for Secure TSC and `apic_update_callback()` for SNP AP wakeup.
- Supplies GHCB and CA mappings to EFI runtime code.
- Registers sysfs VMPL reporting and platform devices during initcalls.

## Risks
- Page-state changes are fatal on protocol drift or bad hypervisor responses; several paths terminate the guest immediately.
- Guest-message sequencing is security-sensitive; retry logic is built around preventing AES-GCM IV reuse.
- AP/VMSA lifecycle is complex around hotplug and kexec; leaks or stale VMSA state can strand CPUs or corrupt dump handling.
- The file mixes early-boot, runtime, crypto, and kexec concerns, so regressions can be subtle and phase-specific.

## Test/Build Signals
- Built as part of x86 SEV guest support; no standalone self-test is defined here.
- Runtime signals are boot logs (`report_snp_info()`, `sev_show_status()`), sysfs VMPL exposure, and successful registration of `sev-guest` / `tpm-svsm`.
- Failure modes are explicit: `WARN()`, rate-limited `pr_err()`, and `sev_es_terminate()` calls provide strong boot/runtime diagnostics.
