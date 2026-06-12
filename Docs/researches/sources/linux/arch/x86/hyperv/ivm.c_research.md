# Research: sources/linux/arch/x86/hyperv/ivm.c

## Purpose
This file implements Hyper-V isolation-VM support for SNP and TDX guests, including paravisor MSR mediation, GHCB/GHCI hypercall paths, AP bring-up for SNP, and encrypted/shared GPA visibility management.

## Important APIs/Data Structures
- `union hv_ghcb` is a Hyper-V-specific GHCB overlay used for SNP paravisor hypercalls.
- `hv_ghcb_hypercall()`, `hv_snp_hypercall()`, and `hv_tdx_hypercall()` provide the architecture-specific call paths.
- `hv_ivm_msr_write()` and `hv_ivm_msr_read()` abstract paravisor-mediated MSR access.
- GPA-visibility accounting uses `struct hv_enc_pfn_region` and the list helpers `hv_list_enc_add()` / `hv_list_enc_remove()`.
- `hv_vtom_init()` installs encryption-transition hooks into `x86_platform.guest`.

## Control Flow
- In SNP-with-paravisor mode, the file negotiates the GHCB protocol, uses a per-CPU mapped GHCB page, and performs `VMGEXIT`-based hypercalls or MSR operations.
- In fully enlightened SNP mode without paravisor, it builds VMSA state and starts secondary CPUs through `HVCALL_START_VP`.
- For TDX guests, MSR accesses and hypercalls are routed through TDX GHCI.
- Shared/private memory transitions are tracked in a PFN region list, temporarily mark pages non-present during conversion, call Hyper-V to modify host visibility, and restore PTE presence afterward.

## Dependencies
- Depends on AMD SEV-SNP, Intel TDX, Hyper-V isolation metadata, page-encryption helpers, and per-CPU Hyper-V hypercall buffers.
- Uses platform hooks for guest memory-encryption transitions and kexec cleanup.

## Integration Points
- Called from `hv_init.c` for guest-ID writes, isolation detection, and early VM configuration.
- Exports isolation-type queries and paravisor MSR helpers used by other Hyper-V paths.
- Supplies `x86_platform.guest.*` callbacks controlling encrypted/shared memory conversion in isolation VMs.

## Risks
- The file crosses multiple confidential-computing ABIs; paravisor, SNP, TDX, and non-isolated cases must all remain consistent.
- PFN-region accounting must stay correct across failures, kexec, and partial conversions or host visibility may leak or remain stale.
- Memory-transition sequencing is exception-sensitive; the temporary non-present strategy exists specifically to avoid #VC/#VE hazards.

## Test/Build Signals
- Strong runtime signals include successful isolated-VM boot, AP bring-up in SNP, correct paravisor MSR access, and working shared/private memory transitions for devices and hypercalls.
- Config-dependent stub behavior also matters when the underlying AMD or TDX support is absent.
