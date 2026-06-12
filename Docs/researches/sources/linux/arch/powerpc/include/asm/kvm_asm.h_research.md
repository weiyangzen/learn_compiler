# Research: sources/linux/arch/powerpc/include/asm/kvm_asm.h

## Purpose
Collects low-level KVM-for-PowerPC constants that must be shared between C and assembly code. The file is mostly architectural numbering: interrupt vectors, guest-mode states, resume flags, and helper macros for 32-bit versus 64-bit assembly save/restore sequences.

## Important APIs/Data Structures
Important definitions include `PPC_STD`/`PPC_LD`, `VCPU_SIZE_*`, the `BOOKE_INTERRUPT_*` and `BOOK3S_INTERRUPT_*` families, `BOOK3S_IRQPRIO_*`, `BOOK3S_HFLAG_*`, `RESUME_*`, `KVM_GUEST_MODE_*`, and `PO_XOP_OPCODE_MASK`.

## Control Flow
There is no substantive runtime code in the header. Control flow is encoded as shared numeric contracts: trap handlers branch based on the interrupt constants, guest entry/exit code interprets resume flags, and instruction decoders use the opcode mask.

## Dependencies
Dependencies are minimal by design so assembly can include it. The main dependency is the configuration split on `CONFIG_64BIT`, `CONFIG_SPE_POSSIBLE`, and `CONFIG_PPC_E500MC` to select the right store/load helper or interrupt inventory.

## Integration Points
This header integrates directly with KVM trap vectors, entry trampolines, instruction emulation, and vCPU memory-layout assumptions. Any assembly in the KVM path that saves guest state or interprets exceptions uses these constants.

## Risks
Risk is mostly contract drift: if a C-side enum or structure layout changes without the matching assembly update, guest entry/exit will break in ways that are hard to debug. The interrupt-number space is also architecture-specific enough that accidental reuse is dangerous.

## Test/Build Signals
Build signals come from both C and assembly compilation for BookE and Book3S KVM paths. Runtime coverage should include guest entry/exit, interrupt injection for each architecture family, and prefixed-instruction or opcode decode paths that rely on the shared constants.
