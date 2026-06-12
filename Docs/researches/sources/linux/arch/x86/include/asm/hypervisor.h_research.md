# Research: sources/linux/arch/x86/include/asm/hypervisor.h

## Purpose
Defines x86 hypervisor-type IDs and, when guest support is enabled, the registration structure and globals used to detect and initialize a specific hypervisor backend.

## Important APIs/Data Structures
- Exported or inline routines: `init_hypervisor_platform`
- Key data structures: structs `hypervisor_x86`, `x86_hyper_init`, `x86_hyper_runtime`; enums `x86_hypervisor_type`.
- Important macros/constants: `_ASM_X86_HYPERVISOR_H`

## Control Flow
Guest builds expose a `struct hypervisor_x86` table per hypervisor, `init_hypervisor_platform()` selects one at boot, and later code checks `x86_hyper_type` or `hypervisor_is_type()` to branch on the active environment.

## Dependencies
- Direct includes: `<asm/kvm_para.h>`, `<asm/x86_init.h>`, `<asm/xen/hypervisor.h>`.
- Build signal from the file itself: approximately 85 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Bridges hypervisor detection with x86 init/runtime callback tables for VMware, Hyper-V, Xen, KVM, Jailhouse, ACRN, bhyve, and native fallback behavior.

## Risks
The detection and callback contract determines which paravirt or guest hooks the rest of the kernel sees. Misclassification can enable the wrong backend globally.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
