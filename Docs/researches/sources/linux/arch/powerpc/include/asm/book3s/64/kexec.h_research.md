# Research: sources/linux/arch/powerpc/include/asm/book3s/64/kexec.h

## Purpose
Resets Book3S 64-bit security- and debug-related SPRs before kexec transitions. It ensures the next kernel starts from a predictable access-control state.

## Important APIs/Data Structures
The only local API is `reset_sprs()`. It touches `SPRN_AMR`, `SPRN_UAMOR`, `SPRN_IAMR`, `SPRN_CIABR`, `SPRN_DEXCR`, and `SPRN_HASHKEYR`, and uses `plpar_set_ciabr(0)` when not in hypervisor mode.

## Control Flow
At runtime `reset_sprs()` checks CPU feature bits in increasing ISA generations and clears the relevant registers for each supported level, then issues `isync()` before the kexec handoff. Hypervisor capability determines whether CIABR is cleared locally or via a pseries hypercall wrapper.

## Dependencies
Depends on `plpar_wrappers.h`, `cpu_has_feature()`, and the architecture register definitions supplied elsewhere. It is meaningful only on Book3S 64-bit kernels with kexec paths.

## Integration Points
Called from PowerPC kexec transition code to sanitize architectural state before the new kernel takes control. It bridges MMU/security register handling and platform hypervisor constraints.

## Risks
Missing a relevant register clear can leak access policy or debug state into the next kernel. The feature-gated branches need to track ISA evolution carefully as newer registers appear.

## Test/Build Signals
Build signal is successful inclusion in kexec-enabled PPC64 code. Runtime validation is mainly indirect: successful kexec boots and absence of inherited AMR/IAMR/CIABR/DEXCR state in the next kernel.
