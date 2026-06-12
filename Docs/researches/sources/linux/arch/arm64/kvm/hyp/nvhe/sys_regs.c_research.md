# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/sys_regs.c

## Purpose
This file defines the protected-VM system-register policy. It synthesizes a restricted ID register view, enumerates which sysregs are host-handled vs hyp-handled vs trapped as RAZ/WI or undef, and services trapped SYS64 exits for protected guests.

## Important APIs/data structures
- The `id_aa64*_*_sys_val` globals are sanitized host feature-register copies used as the basis for protected-VM feature exposure.
- `struct pvm_ftr_bits` and the `pvmid_*` tables describe per-field maxima and optional VM feature predicates.
- `pvm_sys_reg_descs[]` is the sorted policy table for protected sysreg accesses.
- `kvm_init_pvm_id_regs()` materializes the protected ID register array once per VM.
- `kvm_check_pvm_sysreg_table()` validates ordering and uniqueness assumptions.
- `kvm_handle_pvm_sysreg()` and `kvm_handle_pvm_restricted()` are the guest-exit handlers.

## Control flow
- During VM or vCPU setup, protected VMs call `kvm_init_pvm_id_regs()`, which walks the AArch64 ID-register encoding range and stores synthesized values into `kvm->arch.id_regs`.
- On a trapped SYS64 exit, `kvm_handle_pvm_sysreg()` converts the ESR into `sys_reg_params`, looks up the policy descriptor, and either injects undef, punts the exit back to the host, or services the access in EL2.
- Accessor helpers such as `pvm_access_id_aarch64()`, `pvm_access_id_aarch32()`, `pvm_access_raz_wi()`, and `pvm_idst_access()` implement the actual read/write semantics.

## Dependencies
- Uses generic KVM sysreg description/search helpers from `../../sys_regs.h`.
- Protected feature decisions depend on VM feature bits and host capabilities discovered elsewhere, including ptrauth, SVE, MTE, RAS, and PMU support.
- Exception injection helpers rely on generic KVM hyp register/PC update utilities.

## Integration points
- `pkvm.c` calls this file during protected vCPU initialization.
- `switch.c` routes protected SYS64 exits here via `kvm_handle_pvm_sys64()`.
- The produced ID register values become guest ABI, so host userspace and guest kernels indirectly depend on this policy remaining consistent.

## Risks
- Any mistake in the feature tables can expose unsupported hardware behavior to protected guests or hide required features from common guest kernels.
- The descriptor table must remain strictly sorted; otherwise `find_reg()` behavior becomes undefined for protected sysreg accesses.
- The split between host-handled and hyp-handled registers is security-sensitive because punting too much to the host weakens protected-guest isolation.

## Test/build signals
- `kvm_check_pvm_sysreg_table()` is a direct build/setup guard against unsorted or duplicate entries.
- The file injects architecturally accurate sync/undef exceptions rather than generic errors, which is a strong correctness signal for guest ABI fidelity.
- Numerous feature tables explicitly encode maximum values rather than booleans, showing the code is built to preserve architectural field semantics.
