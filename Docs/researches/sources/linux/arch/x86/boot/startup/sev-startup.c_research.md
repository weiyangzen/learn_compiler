# Research: sources/linux/arch/x86/boot/startup/sev-startup.c

## Purpose
Handles the early uncompressed-kernel SEV-SNP/SVSM bootstrap that runs after decompression but before the full runtime environment is ready. It manages early private/shared page-state transitions, locates the CC blob, and remaps the SVSM calling area when necessary.

## Important APIs/Data Structures
- `early_set_pages_state`, `early_snp_set_memory_private`, and `early_snp_set_memory_shared` are the early page-state transition helpers later exported through `exports.h`.
- `find_cc_blob` locates the SEV CC blob either from `boot_params` or from `setup_data` for direct-boot cases.
- `svsm_setup` records and remaps the SVSM calling area via the MSR protocol.
- `snp_init` validates the CC blob, caches the secrets page, sets up the CPUID table, and preserves the CC blob pointer in `boot_params`.

## Control Flow
The code first exposes page-state change helpers that open-code the SEV-SNP-enabled check because generic CoCo helpers are not safe this early. `snp_init` then finds the CC blob, validates its magic and secrets-page metadata, copies the firmware CPUID table through `setup_cpuid_table`, optionally remaps the SVSM calling area with `svsm_setup`, and finally caches the CC blob address back into `boot_params` for later users.

## Dependencies
Depends on the shared `sev-shared.c` implementation, SEV/SNP structures, boot params, page-state-change primitives, and SVSM calling conventions.

## Integration Points
Bridges the compressed-stage CC blob handoff with the early uncompressed kernel. The functions exported through `exports.h` are also reused by runtime SEV code that needs these exact early helpers.

## Risks
The file runs in a fragile address-space window where the kernel is still identity-mapped and generic infrastructure is unavailable. Bad CC blob contents, secrets-page metadata, or SVSM communication failures lead directly to guest termination.

## Test/Build Signals
Build signal is successful inclusion in the startup PI objects and export via `exports.h`. Runtime signal is correct SNP initialization and usable SVSM communication before normal kernel init takes over.
