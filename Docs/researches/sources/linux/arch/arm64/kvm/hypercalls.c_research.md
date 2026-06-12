# Research: sources/linux/arch/arm64/kvm/hypercalls.c

## Purpose
This file implements ARM SMCCC/KVM hypercall handling for arm64 guests. It decides whether a firmware call is handled in-kernel, denied, or forwarded to userspace; answers feature discovery calls; exposes configurable firmware feature bitmaps; and manages per-VM SMCCC filter policy.

## Important APIs/Data Structures
- Hypercall dispatcher: `kvm_smccc_call_handler(struct kvm_vcpu *vcpu)`.
- Filter helpers: `kvm_smccc_set_filter()`, `kvm_smccc_filter_get_action()`, `kvm_smccc_get_action()`.
- Lifecycle: `kvm_arm_init_hypercalls()`, `kvm_arm_teardown_hypercalls()`.
- Firmware register API: `kvm_arm_get_fw_num_regs()`, `kvm_arm_copy_fw_reg_indices()`, `kvm_arm_get_fw_reg()`, `kvm_arm_set_fw_reg()`.
- VM attribute API: `kvm_vm_smccc_has_attr()`, `kvm_vm_smccc_set_attr()`.
- Main data state: `struct kvm_smccc_features` and the maple-tree-backed `kvm->arch.smccc_filter`.

## Control Flow
- `kvm_smccc_call_handler()` first resolves a filter action:
  - handle locally,
  - deny by returning `NOT_SUPPORTED`,
  - or prepare a `KVM_EXIT_HYPERCALL` for userspace.
- Locally handled calls then switch on `func_id` to service version discovery, architecture workaround queries, PV time, stolen-time setup, vendor UID/features, KVM PTP, TRNG, or PSCI.
- Filter configuration inserts reserved “always handle in-kernel” architecture ranges before user entries are added, preventing userspace from spoofing architectural firmware behavior.
- Firmware register setters validate values, bitmaps, and “VM already ran” constraints before mutating per-VM state.

## Dependencies
- Uses ARM SMCCC definitions from `<linux/arm-smccc.h>` and KVM firmware helpers from `<kvm/arm_hypercalls.h>` and `<kvm/arm_psci.h>`.
- Relies on architecture-side mitigation state helpers such as `arm64_get_spectre_v2_state()`, `arm64_get_spectre_v4_state()`, and `arm64_get_spectre_bhb_state()`.
- Uses kernel maple tree helpers to store filter ranges.

## Integration Points
- Invoked when guest SMC/HVC traps are routed to KVM firmware emulation.
- Userspace can configure SMCCC filtering through the VM attribute path.
- Firmware feature bitmaps surfaced here are also exposed through one-reg interfaces.

## Risks
- The filter policy is security-sensitive because it controls whether userspace can impersonate firmware behavior.
- Spectre workaround reporting intentionally hides or rewrites some states depending on guest-visible CPU features such as SSBS.
- Per-VM mutability is constrained after first run; callers that ignore `-EBUSY` semantics could assume configuration changes took effect when they did not.

## Test/Build Signals
- The file contains several validation gates that return `-EINVAL`, `-ENOENT`, `-EBUSY`, or userspace exits depending on misuse.
- Successful build depends on alignment between SMCCC constant sets, KVM register IDs, and mitigation helper APIs.
