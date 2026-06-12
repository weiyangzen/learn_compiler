# Research: sources/linux/arch/arm64/kvm/guest.c

## Purpose
This file implements the userspace-facing ARM64 vCPU register interface for KVM. It validates register IDs and sizes, copies core and SVE state to and from userspace, exposes event injection/query APIs, and handles a few architecture-specific vCPU attributes.

## Important APIs/Data Structures
- Core register helpers: `core_reg_size_from_offset()`, `core_reg_addr()`, `get_core_reg()`, and `set_core_reg()`.
- SVE handling uses `struct sve_state_reg_region`, `get_sve_vls()`, `set_sve_vls()`, `sve_reg_to_region()`, `get_sve_reg()`, and `set_sve_reg()`.
- Public entry points include `kvm_arm_num_regs()`, `kvm_arm_copy_reg_indices()`, `kvm_arm_get_reg()`, `kvm_arm_set_reg()`, `__kvm_arm_vcpu_get_events()`, `__kvm_arm_vcpu_set_events()`, guest-debug ioctls, attr get/set/has helpers, and `kvm_vm_ioctl_mte_copy_tags()`.

## Control Flow
- Core register access decodes a `KVM_GET/SET_ONE_REG` ID into an offset, validates alignment and size, maps it to `struct kvm_regs`-backed storage, and copies to or from userspace.
- AArch32 mode writes additionally narrow architected GPRs and PC back to 32 bits after `set_core_reg()`.
- SVE register access first validates whether SVE is enabled and finalized, translates a UAPI reg ID into offsets in `vcpu->arch.sve_state`, then copies exact payload bytes and zero-pads user-visible holes where needed.
- Register enumeration builds a flat list of core, SVE, firmware, and sysreg IDs for `KVM_GET_REG_LIST`.
- Event injection commits pending SEAs immediately, validates optional SError ESR payloads, and may force an immediate PC/exception-state commit through `commit_pending_events()`.
- MTE tag copying walks guest PFNs page by page under `slots_lock`, tags or clears memory, and returns a short byte count on partial completion.

## Dependencies
- Uses KVM ARM sysreg and firmware-register layers, SVE signal-layout macros, PMU/timer/pvtime attribute helpers, and MTE memory-tag APIs.
- Depends on userspace copy helpers and memslot/page translation code in generic KVM.

## Integration Points
- This is the main bridge between userspace VMM register management and in-kernel vCPU state.
- Nested virtualization state, SError state, and SVE configuration written here are later consumed by hyp entry/exit and trap handlers.
- `kvm_vm_ioctl_mte_copy_tags()` integrates with guest memory slots and dirty logging policy.

## Risks
- Reg ID decoding is brittle; incorrect size or alignment handling would corrupt unrelated vCPU state.
- SVE vector-length negotiation is strict and intentionally rejects non-prefix subsets of host-supported VQs.
- Event injection commits state eagerly in some cases, so userspace sequencing mistakes can become architectural guest-visible behavior.
- MTE tag copying mixes uaccess, folio tagging, and memslot locking, making partial-failure cleanup important.

## Test/Build Signals
- Runtime validation is extensive: many `-EINVAL`, `-ENOENT`, `-EPERM`, and `WARN_ON()` paths cover malformed reg IDs and invalid feature states.
- Build-time assumptions are guarded with `BUILD_BUG_ON()` around SVE register layout.
- No direct tests are embedded; strongest signals come from KVM userspace API selftests, SVE save/restore tests, and MTE guest memory tests.
