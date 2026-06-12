# Research: sources/linux/arch/arm64/kvm/fpsimd.c

## Purpose
This file coordinates host and guest ownership of FP/SIMD/SVE state around guest entry and exit. It does not perform the EL2 trap handling itself; it prepares metadata so hyp code can lazily save or restore the right state.

## Important APIs/Data Structures
- Public hooks are `kvm_arch_vcpu_load_fp()`, `kvm_arch_vcpu_ctxflush_fp()`, `kvm_arch_vcpu_ctxsync_fp()`, and `kvm_arch_vcpu_put_fp()`.
- `struct cpu_fp_state` is assembled in `kvm_arch_vcpu_ctxsync_fp()` to bind guest FP or SVE state back to CPU ownership tracking.
- Host ownership is tracked through per-CPU `host_data_ptr(fp_owner)` and the thread flag `TIF_FOREIGN_FPSTATE`.

## Control Flow
- `kvm_arch_vcpu_load_fp()` runs before guest entry, forces host FP/SVE/SME state to memory with `fpsimd_save_and_flush_cpu_state()`, and marks the CPU FP registers free for guest takeover.
- `kvm_arch_vcpu_ctxflush_fp()` runs just before non-preemptible guest entry and clears ownership again if intervening host work used foreign FP state.
- `kvm_arch_vcpu_ctxsync_fp()` runs after guest exit; if the guest still owns FP regs, it binds guest FPSIMD or SVE state to the CPU and clears the foreign-state thread flag.
- `kvm_arch_vcpu_put_fp()` is the final flush path and writes guest registers back if they are still resident in hardware.

## Dependencies
- Uses generic ARM64 FP state helpers from `asm/fpsimd.h`.
- Consults KVM guest capability helpers such as `guest_owns_fp_regs()`, `vcpu_has_sve()`, and `kvm_has_fpmr`-adjacent saved sysregs in the vCPU context.
- Assumes interrupt state constraints, especially for `kvm_arch_vcpu_ctxsync_fp()`.

## Integration Points
- Hyp entry/exit paths in `hyp/include/hyp/switch.h` and `hyp/fpsimd.S` perform the actual lazy trap-driven save/restore and rely on these host-side ownership markers.
- vCPU lifecycle code calls these hooks around world switch boundaries.

## Risks
- Host/guest FP ownership bugs can leak register contents across privilege boundaries or lose guest vector state.
- The code assumes SME guests are unsupported; future SME enablement would require reworking `svcr`, `za`, and ownership handling.
- Missing the IRQ-disabled precondition after guest exit could race FP state tracking.

## Test/Build Signals
- Runtime checks include `BUG_ON(!current->mm)` and `WARN_ON_ONCE()` for unexpected SME `SVCR` state or bad IRQ state.
- There are no standalone tests here; validation is mostly through guest FP/SVE execution paths and context-switch stress.
