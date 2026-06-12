# Research: sources/linux/arch/powerpc/include/asm/kvm_booke.h

## Purpose
Supplies BookE-specific KVM helpers and constants for manipulating guest architectural state. Compared with Book3S, it is a narrower specialization centered on direct register accessors and BookE-only instruction/feature definitions.

## Important APIs/Data Structures
Important definitions are `KVMPPC_NR_LPIDS`, `KVMPPC_INST_EHPRIV`, `EHPRIV_OC_SHIFT`, `EHPRIV_OC_DEBUG`, and the accessor inlines `kvmppc_set/get_gpr`, `kvmppc_set/get_cr`, `kvmppc_set/get_xer`, `kvmppc_set/get_ctr`, `kvmppc_set/get_lr`, `kvmppc_set/get_pc`, `kvmppc_set/get_fpr`, `kvmppc_get_fault_dar`, `kvmppc_need_byteswap()`, and `kvmppc_supports_magic_page()`.

## Control Flow
Runtime control flow is simple: higher-level BookE KVM code calls these inlines to read or mutate `vcpu->arch` state. `kvmppc_supports_magic_page()` folds configuration into a runtime boolean, while the rest are direct field accessors with no secondary behavior.

## Dependencies
Dependencies are `linux/kvm_host.h`, `linux/types.h`, and the expectation that `struct kvm_vcpu_arch` contains BookE register, FP, and fault fields. Some helpers only exist or return meaningful data under `CONFIG_BOOKE` or `CONFIG_KVM_E500V2`.

## Integration Points
The header integrates with BookE instruction emulation, exception injection, and ioctl-visible register handling by giving common code a uniform accessor surface over the BookE vCPU state layout.

## Risks
Risk is mostly structural: these helpers are tightly coupled to `vcpu->arch` field placement. If the underlying BookE arch struct changes, the helpers will still compile but may become semantically wrong, especially for FP state or fault-address access.

## Test/Build Signals
Build signals should include BookE and e500v2 configurations. Runtime validation is best done with guest register read/write tests, EHPRIV debug emulation paths, and magic-page feature exposure checks.
