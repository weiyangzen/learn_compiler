# Research: sources/linux/arch/arm64/kvm/hyp/vgic-v2-cpuif-proxy.c

## Purpose
This file emulates trapped guest accesses to the GICv2 virtual CPU interface window from EL2. It acts as a narrow MMIO proxy for the GICV region when the guest faults on that CPU interface mapping.

## Important APIs/Data Structures
- `__vgic_v2_perform_cpuif_access(struct kvm_vcpu *vcpu)`: sole public entrypoint.
- `__is_be(struct kvm_vcpu *vcpu)`: detects guest endianness from SPSR/SCTLR state.
- Inputs come from `struct kvm_vcpu`, `struct kvm`, and `struct vgic_dist`.
- The actual backing base is `kvm_vgic_global_state.vcpu_hyp_va`.

## Control Flow
- The handler reconstructs the fault IPA from HPFAR and HFAR offset bits.
- It rejects faults outside the `vgic_cpu_base .. vgic_cpu_base + KVM_VGIC_V2_CPU_SIZE` window.
- It enforces 32-bit aligned accesses only; illegal accesses are skipped and reported as handled with error (`-1`).
- Accesses into the deactivate register range are not proxied and instead fall back to the normal exit path.
- For writes, it reads the guest register, endian-corrects if needed, and issues `writel_relaxed()`.
- For reads, it performs `readl_relaxed()`, endian-corrects for big-endian guests, writes the value back to the trapped guest register, and skips the instruction.

## Dependencies
- Uses fault decoding helpers from `<asm/kvm_emulate.h>` and address helpers from `<asm/kvm_mmu.h>`.
- Uses `__kvm_skip_instr()` from `<hyp/adjust_pc.h>`.
- Depends on global vgic state and ARM GICv2 register layout definitions from `<linux/irqchip/arm-gic.h>`.

## Integration Points
- This code is built into the VHE hyp objects via `hyp/vhe/Makefile`.
- It participates in the hyp exit path when a guest MMIO fault is identified as a GICV CPU-interface access.
- It complements the GICv3 sysreg emulation path in `vgic-v3-sr.c`; this file is specifically for the MMIO-compatible v2 CPU interface.

## Risks
- The handler assumes only 32-bit aligned accesses are architecturally meaningful for this path.
- Endianness correction is manual; any mismatch between guest view and MMIO accessor semantics would corrupt register data.
- Returning `0` for deactivation accesses deliberately punts them to slower handling, so call sites must preserve that distinction.

## Test/Build Signals
- The file is small and single-purpose; the main build signal is successful linkage into the hyp/VHE object list.
- Control-flow checks are explicit and return tri-state results (`1`, `0`, `-1`), which callers can use as behavioral signals during fault handling.
