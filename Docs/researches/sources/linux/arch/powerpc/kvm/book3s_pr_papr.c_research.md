# Research: sources/linux/arch/powerpc/kvm/book3s_pr_papr.c

## Purpose
This file implements the PAPR hypercall surface for Book3S PR guests. It handles HPT entry management hypercalls directly against the guest hash page table, forwards selected device and interrupt hypercalls to shared helpers, and controls which hcalls are available to a given VM.

## Important APIs/Data Structures
- Core dispatch:
  - `int kvmppc_h_pr(struct kvm_vcpu *vcpu, unsigned long cmd)`
  - `int kvmppc_hcall_impl_pr(unsigned long cmd)`
  - `void kvmppc_pr_init_default_hcalls(struct kvm *kvm)`
- HPT manipulation helpers:
  - `get_pteg_addr()`
  - `kvmppc_h_pr_enter()`
  - `kvmppc_h_pr_remove()`
  - `kvmppc_h_pr_bulk_remove()`
  - `kvmppc_h_pr_protect()`
- Other hypercall adapters:
  - `kvmppc_h_pr_logical_ci_load()/store()`
  - `kvmppc_h_pr_set_mode()`
  - `kvmppc_h_pr_put_tce*()` and `kvmppc_h_pr_stuff_tce()`
  - `kvmppc_h_pr_xics_hcall()`
- Key VM state:
  - `vcpu->kvm->arch.enabled_hcalls`
  - `vcpu->kvm->arch.hpt_mutex`
  - guest SDR1 from `struct kvmppc_vcpu_book3s`

## Control Flow
- `kvmppc_h_pr()` first checks `enabled_hcalls`; disabled opcodes fail with `EMULATE_FAIL`.
- It then dispatches by PAPR opcode:
  - `H_ENTER` inserts an HPTE into the guest HPT image after reading the target PTEG from userspace memory and finding a free slot.
  - `H_REMOVE`, `H_BULK_REMOVE`, and `H_PROTECT` read/modify guest HPTEs under `hpt_mutex`, update guest-visible return registers, and trigger guest TLB invalidation via `vcpu->arch.mmu.tlbie()`.
  - `H_CEDE` halts the vCPU after enabling guest external interrupts.
  - logical CI load/store, TCE, and XICS hypercalls are forwarded to common helpers.
  - `H_RTAS` dispatches only if RTAS tokens have been installed; it enters the RTAS helper under SRCU and returns success in guest register `r3`.
- `kvmppc_hcall_impl_pr()` advertises which hcalls exist in this backend.
- `kvmppc_pr_init_default_hcalls()` seeds `enabled_hcalls` with the pre-existing compatibility set, intentionally excluding `H_RTAS`.

## Dependencies
- Uses Book3S KVM register/MMU helpers from `<asm/kvm_ppc.h>` and `<asm/kvm_book3s.h>`.
- Relies on guest HPT semantics, endian conversion, and TLB invalidate helper `compute_tlbie_rb()`.
- Depends on:
  - RTAS support in `book3s_rtas.c`
  - XICS support in `book3s_xics.c`
  - optional sPAPR TCE IOMMU helpers under `CONFIG_SPAPR_TCE_IOMMU`
- Reads and writes the guest HPT image via `copy_from_user()`/`copy_to_user()`, meaning the HPT lives in userspace memory.

## Integration Points
- Invoked from the syscall exit path in `book3s_pr.c` when the guest executes the PAPR `sc 1` hypercall instruction.
- Shares the enabled-hcall bitmap with VM setup/userspace policy.
- Couples to the PR MMU implementation through guest TLB invalidation and SDR1-derived HPT layout calculations.
- Bridges to RTAS and XICS subsystems rather than reimplementing those interfaces locally.

## Risks
- HPT mutation is mediated through userspace memory copies, so failures in the userspace HPT backing region surface as hypercall failure paths.
- The code assumes guest SDR1 and HPTE layout are sane enough to derive PTEG addresses safely; malformed guest state can still produce repeated `H_FUNCTION`/`H_NOT_FOUND` behavior.
- `H_RTAS` is not in the default enabled-hcall list, so guest firmware/userspace must coordinate token setup and hcall enablement separately.
- Many operations are config-dependent; unsupported TCE or interrupt-controller configurations fall back to `EMULATE_FAIL`, pushing work back to the outer exit path.

## Test/Build Signals
- Build behavior depends on `CONFIG_SPAPR_TCE_IOMMU` and `CONFIG_KVM_XICS`.
- Runtime validation comes from guest firmware/kernel hypercalls succeeding, guest registers receiving PAPR return codes, and TLB invalidation happening when HPT entries are removed or protected.
- The default enabled-hcall table is a compatibility signal: older userspace expects these operations to be active without explicit opt-in.
