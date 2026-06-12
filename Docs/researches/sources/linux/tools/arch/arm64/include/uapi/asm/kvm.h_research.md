# Research: sources/linux/tools/arch/arm64/include/uapi/asm/kvm.h

## Purpose
- Defines the arm64 architecture-specific KVM UAPI used by userspace VMMs and Linux tools that inspect or build KVM ioctl payloads.

## Important APIs/Data Structures
- `struct kvm_regs`, `kvm_vcpu_init`, `kvm_fpu`, debug, PMU, MTE tag-copy, timer, and counter-offset structures define user-visible VM/VCPU state.
- `KVM_ARM_TARGET_*`, `KVM_ARM_VCPU_*`, VGIC groups, timer registers, SVE register IDs, firmware feature bitmaps, and SMCCC controls define ioctl attributes.
- `ARM64_SYS_REG()` and `KVM_REG_ARM64_SYSREG_*` encode system-register one-reg IDs.

## Control Flow
- No executable control flow exists; the header defines structs, bitfields, ioctl attribute IDs, and register ID encodings.
- Userspace control flow built on this header typically creates a VM/VCPU, queries capabilities, initializes target features, and then gets or sets these register/device attributes through KVM ioctls.

## Dependencies
- Depends on Linux UAPI fixed-width types and common KVM constants from `<linux/kvm.h>`/tools include paths.
- Architecture-specific constants must match the running kernel UAPI exactly for ioctl payload layout.

## Integration Points
- Integrated with KVM ioctls such as VCPU init, GET/SET regs, ONE_REG access, device attributes, interrupt injection, and VM attributes.
- Used by VMMs, kvm selftests, perf tooling, and trace decoders that need architecture-specific KVM layouts.
- Part of the tools architecture header overlay for cross-architecture userspace builds.

## Risks
- Because this mirrors architecture ABI or kernel-side definitions for tools, local edits can silently desynchronize perf, KVM, or utility builds from the kernel contract.
- Struct layout, padding, and register ID values are ABI; changing them breaks userspace/kernel compatibility.
- Feature bits and capability-gated sections require consumers to query support before using newer fields.
- Large architecture headers are easy to partially sync, leaving constants that compile but do not match kernel behavior.

## Test/Build Signals
- Build signal is successful preprocessing or compilation of a tool that includes this header; there is no standalone unit test in the file itself.
- Runtime validation comes from KVM selftests or VMM ioctl paths successfully getting/setting the documented state on a matching kernel.
