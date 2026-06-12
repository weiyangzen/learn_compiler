# Research: sources/linux/arch/x86/include/asm/kvm_vcpu_regs.h

## Purpose
Assigns stable numeric slots for the general-purpose register array used by x86 KVM virtual CPUs.

## Important APIs/Data Structures
- `__VCPU_REGS_RAX` through `__VCPU_REGS_RDI` define the base eight register indexes.
- On 64-bit builds, `__VCPU_REGS_R8` through `__VCPU_REGS_R15` extend the numbering for the extra registers.

## Control Flow
- The file is entirely declarative. `CONFIG_X86_64` controls whether the upper register indexes exist.

## Dependencies
- Has no include dependencies; it is meant to be a lightweight indexing header.

## Integration Points
- Consumed by `kvm_host.h` to form `enum kvm_reg`, and then by vendor and common x86 KVM code to index `vcpu->arch.regs[]` consistently.

## Risks
- The values are effectively ABI for internal KVM code. Reordering them would corrupt register save/restore logic across the x86 backend.
- Code that assumes 64-bit-only slots must still be guarded because the header omits them on 32-bit builds.

## Test/Build Signals
- The only build signal is `CONFIG_X86_64`.
- Validation is indirect: all KVM code that indexes register arrays must compile and agree on the same numbering.
