# Research: sources/linux/arch/riscv/kvm/vcpu_sbi_system.c

## Purpose
Implements the SBI system suspend extension, but only as a guarded userspace-forwarded operation.

## Important APIs/data structures
- `kvm_sbi_ext_susp_handler()`: validates the suspend request and forwards it.
- `vcpu_sbi_ext_susp`: extension descriptor marked `default_disabled`.

## Control flow
- Only `SBI_EXT_SUSP_SYSTEM_SUSPEND` is recognized.
- The handler requires the suspend type to be suspend-to-RAM, requires the caller to be in supervisor context (`SR_SPP`), verifies that the resume address GPA is accessible, and checks that all other vCPUs are stopped.
- If valid, it preloads reset state for the calling vCPU and exits to userspace through the generic SBI forward path.

## Dependencies
- Uses KVM guest-memory address validation and vCPU mp-state helpers.
- Depends on userspace to implement the actual system suspend semantics.

## Integration points
- Disabled by default, so userspace must explicitly enable the extension if it wants to advertise/handle guest system suspend.
- Shares the reset-state machinery with other SBI lifecycle flows.

## Risks
- Validation is intentionally strict; partially running guests cannot suspend.
- Userspace forwarding means guest-visible behavior depends on VMM support, not just kernel support.

## Test/build signals
- Runtime signal is `KVM_EXIT_RISCV_SBI` for valid suspend requests and in-kernel SBI errors for invalid type/state/address combinations.
