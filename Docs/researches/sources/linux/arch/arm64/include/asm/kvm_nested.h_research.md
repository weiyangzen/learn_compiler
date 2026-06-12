# Research: sources/linux/arch/arm64/include/asm/kvm_nested.h

## Purpose
Defines the arm64 nested-virtualization helper API: feature detection, EL2-to-EL1 register translation, nested stage-2 translation result handling, and supported TLBI/sysreg behaviors for virtual EL2 guests.

## Important APIs/Data Structures
Key helpers are `vcpu_has_nv()`, `translate_tcr_el2_to_tcr_el1()`, `translate_cptr_el2_to_cpacr_el1()`, `translate_sctlr_el2_to_sctlr_el1()`, `translate_ttbr0_el2_to_ttbr0_el1()`, nested MMU lookup and iteration helpers, `struct kvm_s2_trans` accessors, `kvm_s2_trans_exec_el0/el1()`, `kvm_walk_nested_s2()`, `kvm_s2_handle_perm_fault()`, TLBI support validators, `limit_nv_id_reg()`, `kvm_auth_eretax()`, and range-decoding helpers such as `decode_range_tlbi()` and `ps_to_output_size()`.

## Control Flow
The header first decides whether nested virtualization is actually available to a given vCPU, then offers translation helpers that reinterpret EL2 control registers into their guest-visible EL1 equivalents for virtual EL2 execution. Later helpers decode nested stage-2 walk results, permission and execute semantics, supported TLB invalidation encodings, and nested pointer-authenticated return handling.

## Dependencies
Depends on generic KVM host types, `kvm_emulate.h`, `kvm_pgtable.h`, arm64 sysreg encodings, feature probing, and optionally pointer authentication support.

## Integration Points
Used by nested-virtualization trap handlers, virtual EL2 sysreg emulation, nested stage-2 MMU management, and TLB invalidation code that must validate guest-issued TLBI operations before forwarding or emulating them.

## Risks
Nested virtualization magnifies architectural corner cases. Incorrect EL2-to-EL1 translation, execute-permission interpretation, or TLBI validation can create silent guest-hypervisor misbehavior that only appears under L1/L2 nested workloads.

## Test/Build Signals
Signals are nested KVM selftests, successful L1 hypervisor boot inside a guest, correct nested stage-2 fault injection, and valid handling of range-based TLBI and pointer-authenticated ERET flows.
