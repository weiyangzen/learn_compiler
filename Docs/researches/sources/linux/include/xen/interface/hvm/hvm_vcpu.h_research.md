# Research: sources/linux/include/xen/interface/hvm/hvm_vcpu.h

## Purpose
This header defines the register context used to initialize or describe HVM vCPU state, with separate layouts for 32-bit and 64-bit x86 modes.

## Important APIs/Data Structures
`struct vcpu_hvm_x86_32` carries 32-bit general registers, instruction pointer, flags, control registers, EFER, and cached segment base/limit/access-right fields. `struct vcpu_hvm_x86_64` carries 64-bit general registers, RIP/RFLAGS, CR0/CR3/CR4, and EFER. `struct vcpu_hvm_context` selects `VCPU_HVM_MODE_32B` or `VCPU_HVM_MODE_64B` and stores the corresponding union member. `vcpu_hvm_context_t` aliases that structure.

## Control Flow
There is no executable flow. A toolstack or guest setup path fills the context, sets `mode`, and passes it to the relevant Xen operation. Xen interprets only the union branch selected by `mode`.

## Dependencies
It includes `../xen.h` for fixed-width Xen public types. It also depends on x86 architectural semantics for segment access-right fields and EFER bits.

## Integration Points
The context complements HVM and PVH startup flows. It connects with boot code that chooses direct long-mode launch or 32-bit/compatibility launch and with hypervisor operations that set vCPU initial state.

## Risks
Segment access-right fields are bit-encoded and must match Intel SDM layout. Using the 64-bit mode structure implies direct long-mode launch; compatibility mode requires the 32-bit structure. Incorrect CR, EFER, or segment state can make the vCPU fail immediately at entry.

## Test/Build Signals
Compile-time checks should preserve struct layouts across architectures. Runtime signals are successful vCPU creation in both 32-bit and 64-bit modes, including paging-enabled starts and compatibility-mode cases.
