# Research: sources/linux/arch/riscv/kvm/vcpu_sbi_forward.c

## Purpose
Defines SBI extensions that KVM does not implement in-kernel and instead forwards to userspace, plus the descriptor metadata that controls whether those extensions are enabled by default.

## Important APIs/data structures
- `vcpu_sbi_ext_experimental`, `vcpu_sbi_ext_vendor`: range descriptors forwarding experimental/vendor SBI IDs.
- `vcpu_sbi_ext_dbcn`, `vcpu_sbi_ext_mpxy`: single-extension forwarders marked `default_disabled`.
- All handlers point at `kvm_riscv_vcpu_sbi_forward_handler()`.

## Control flow
- There is no local logic beyond descriptor declaration.
- The central SBI dispatcher finds these descriptors, and the common forward handler fills `run->riscv_sbi` then exits to userspace.

## Dependencies
- Depends on the common forward helper in [`vcpu_sbi.c`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/riscv/kvm/vcpu_sbi.c).
- Uses SBI extension ID constants from `asm/sbi.h`.

## Integration points
- Userspace VMMs can opt into DBCN and MPXY by enabling the extensions with KVM ONE_REG before first run.
- Experimental/vendor extensions remain a kernel-to-userspace ABI bridge instead of a kernel implementation surface.

## Risks
- Default-disabled policy is significant: enabling these by mistake exposes userspace dependencies to guests unexpectedly.
- Userspace must understand the forwarded IDs; otherwise guest ecalls fail after exit.

## Test/build signals
- Build signal is successful linkage of the exported extension descriptors.
- Runtime signal is `KVM_EXIT_RISCV_SBI` with the matching extension/function IDs when guests call these extensions.
