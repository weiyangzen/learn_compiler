# Research: sources/linux/arch/x86/boot/compressed/mem_encrypt.S

## Purpose
Implements the earliest SEV/SEV-ES assembly helpers used before normal C runtime exists. The file discovers the SME/SEV encryption-bit position, installs a minimal 32-bit #VC handler, and performs an early encrypted-memory sanity check for the `startup_32` path.

## Important APIs/Data Structures
- `get_sev_encryption_bit` probes CPUID leaf `0x8000001f` and `MSR_AMD64_SEV` to return the active C-bit position.
- `sev_es_req_cpuid` issues a GHCB MSR protocol request with `vmmcall` to fetch one CPUID register from the hypervisor.
- `startup32_vc_handler`, `startup32_set_idt_entry`, and `startup32_load_idt` create and install a tiny IDT with only the #VC vector wired.
- `startup32_check_sev_cbit` compares RDRAND-backed plaintext register values with RAM after paging turns on to detect a broken encryption-bit placement.
- Data symbols `sme_me_mask`, `sev_status`, `sev_check_data`, `boot32_idt`, and `boot32_idt_desc` persist bootstrap state.

## Control Flow
The boot path first uses `get_sev_encryption_bit` to learn the page-table encryption bit, then `startup32_load_idt` can arm a minimal exception table for SEV-ES guests. If a #VC arrives on CPUID, `startup32_vc_handler` forwards four GHCB CPUID requests, validates that SEV-related leaves still look sane, patches the saved register frame, skips the intercepted CPUID instruction, and returns with `iret`. Separately, `startup32_check_sev_cbit` enables paging briefly and halts permanently if decrypted/encrypted expectations no longer match. The file finishes by pulling in `sev_verify_cbit.S` for later 64-bit validation logic.

## Dependencies
Depends on x86 MSR/CPUID constants from the included asm headers and on the out-of-file `sev_verify_cbit.S` fragment for the later verification routine. It also relies on the SEV GHCB MSR protocol and `vmmcall`/`VMGEXIT` semantics being honored by the hypervisor.

## Integration Points
Called from the compressed-kernel boot path during SEV detection and early page-table bring-up. The exported data symbols are consumed by later C and assembly startup code, and the IDT loader is a bridge between 32-bit boot assembly and SEV-ES exception handling.

## Risks
This code has no recovery path: protocol mismatch, bogus CPUID replies, or a wrong C-bit mapping lead directly to termination or an infinite halt loop. Its included `sev_verify_cbit.S` body lives outside this subset, so only the local handoff and state layout are visible here.

## Test/Build Signals
Build signal is successful assembly under the AMD memory-encryption configuration with no unexpected relocation requirements. Runtime confidence is narrow and binary: SEV guests either survive the early CPUID/#VC/C-bit checks or stop booting immediately.
