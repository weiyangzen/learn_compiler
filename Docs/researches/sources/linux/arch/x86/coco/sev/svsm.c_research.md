# Research: sources/linux/arch/x86/coco/sev/svsm.c

## Purpose
This file implements SEV-SNP interaction with the Secure VM Service Module (SVSM). It provides boot/runtime SVSM calling-area management, the GHCB/MSR protocol bridge for SVSM calls, batched pvalidate execution through SVSM, attestation-call marshaling, and vTPM access/probing.

## Important APIs/Data Structures
- Global/shared state: `boot_svsm_ca_page`, `boot_svsm_caa_pa`, per-CPU `svsm_caa`, `svsm_caa_pa`.
- Call path: `svsm_perform_call_protocol()` and the internal `svsm_perform_ghcb_protocol()`.
- Page validation: `svsm_pval_pages()`, with helpers `svsm_build_ca_from_psc_desc()` and `svsm_build_ca_from_pfn_range()`.
- Attestation and vTPM: `snp_issue_svsm_attest_req()`, `snp_svsm_vtpm_send_command()`, `snp_svsm_vtpm_probe()`.
- Uses `struct svsm_call`, `struct svsm_ca`, and `struct svsm_pvalidate_call`.

## Control Flow
Callers prepare an SVSM call descriptor and invoke `svsm_perform_call_protocol()`. That disables interrupts, chooses a GHCB-backed or pure-MSR protocol depending on boot state, retries on `-EAGAIN`, and restores interrupts. For pvalidate, the file fills the SVSM calling area with up to `SVSM_PVALIDATE_MAX_COUNT` entries, invokes the SVSM core call, handles resumable errors, and expands 2M size-mismatch failures into 4K sub-operations. Attestation and vTPM operations place request structures in the shared SVSM buffer, issue a typed core/vTPM call, then copy returned lengths or response data back to the caller-visible structure.

## Dependencies
- GHCB exception verification and forwarding from the SEV #VC path.
- SVSM ABI definitions in `asm/sev.h` and related SNP structures.
- Interrupt control and per-CPU CA selection from `internal.h`.

## Integration Points
- `core.c` delegates SNP page validation here when the guest runs under nonzero VMPL with an SVSM present.
- Attestation and vTPM entry points are exported for higher-level guest drivers and platform devices.
- Boot and runtime CA address handling supports both identity-mapped early boot and later kernel virtual mappings.

## Risks
- SVSM protocol handling depends on early-boot address correctness; a wrong CA physical address breaks all later calls.
- Pvalidate batching must preserve `cur_index` semantics correctly or failures will be misattributed or retried incorrectly.
- The file bridges exception-return validation into service-call logic, so GHCB corruption or hypervisor confusion becomes visible here as `-EINVAL` or termination.

## Test/Build Signals
- Runtime validation comes from successful SVSM-backed pvalidate, attestation, and optional vTPM device probing.
- No standalone tests are defined; build success depends on the surrounding SEV/SNP/SVSM ABI headers and call helpers.
