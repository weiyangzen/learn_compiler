# Research: sources/linux/arch/arm64/include/asm/kvm_hyp.h

## Purpose
Declares the EL2-side helper API for arm64 KVM and provides unified sysreg access macros that abstract the encoding differences between VHE and nVHE hypervisors.

## Important APIs/Data Structures
Important interfaces are `read_sysreg_el0/el1/el2`, `write_sysreg_el0/el1/el2`, per-CPU declarations for `kvm_hyp_ctxt`, `kvm_hyp_vector`, and `kvm_init_params`, VGIC save/restore helpers, timer trap helpers, sysreg save/restore entry points for VHE and nVHE, debug/FPSIMD/SVE switch helpers, `__guest_enter()`, host PSCI handling, and pKVM initialization/host-entry functions.

## Control Flow
The main logic is in the sysreg accessor macros. Under VHE they directly map to alias encodings like `*_EL12` and `*_EL02`; otherwise they use alternatives patching so a single binary can switch between VHE-aware and non-VHE encodings based on CPU capabilities. The rest of the header declares the concrete EL2 routines that the host or hyp code calls during guest entry/exit, interrupt-controller switching, and state save/restore.

## Dependencies
Depends on `linux/kvm_host.h`, `asm/alternative.h`, `asm/sysreg.h`, and the split VHE/nVHE build environment. It also relies on KVM context structures defined in `kvm_host.h`.

## Integration Points
This is the handoff surface between common KVM logic and EL2 implementation files. Guest entry, system-register switching, VGIC state transitions, debug handling, FPSIMD/SVE save/restore, and pKVM bring-up all use these declarations and macros.

## Risks
If the unified sysreg accessors select the wrong encoding, the hypervisor will read or write the wrong banked register with catastrophic results. The declared save/restore helpers are also tightly coupled to context-structure layout and CPU feature availability.

## Test/Build Signals
Signals include successful VHE and nVHE builds, clean guest entry/exit, correct VGIC/timer behavior, and working pKVM initialization on supported systems.
