# Research: sources/linux/arch/riscv/kvm/vcpu.c

## Purpose
Core RISC-V KVM VCPU implementation. It owns VCPU lifecycle, interrupt bookkeeping, run-loop entry/exit, host/guest state switching, request handling, stats, and the main ioctl surface.

## Important APIs/Data Structures
- VCPU lifecycle hooks: `kvm_arch_vcpu_create/postcreate/destroy`, `kvm_riscv_reset_vcpu()`.
- Run path: `kvm_arch_vcpu_ioctl_run()`, `kvm_riscv_vcpu_enter_exit()`, `kvm_riscv_check_vcpu_requests()`.
- Interrupt/power helpers: `kvm_riscv_vcpu_set_interrupt()`, `unset_interrupt()`, `has_interrupts()`, power on/off, MP state ioctls.
- CSR/FP/vector/timer/AIA load-put functions coordinate with companion files.
- `kvm_vcpu_stats_desc` and `kvm_vcpu_stats_header` define RISC-V-specific KVM statistics.

## Control Flow
- Creation initializes locks, config, ISA bitmap, vendor IDs, vector/timer/PMU/AIA/SBI state, then performs a reset.
- The run ioctl first completes any pending userspace MMIO/SBI/CSR return, loads the VCPU, then loops: handle generic guest-mode work, update VMID, process KVM requests, update AIA state, flush pending interrupts, sanity-flush TLBs, trace entry, switch to guest, sync state back, trace exit, and dispatch the trap to `kvm_riscv_vcpu_exit()`.
- Load/put paths optimize repeated runs on the same CPU through `kvm_former_vcpu` and `csr_dirty`.
- Reset rebuilds guest context, FP/vector/timer/AIA/SBI state, interrupt bitmaps, and hfence queues.

## Dependencies
- Central integrator for nearly every listed KVM file: AIA, MMU, NaCl, TLB, config, FP, instruction exit, one-reg ISA, timer/vector/SBI helpers.
- Uses tracepoints from `trace.h`.

## Integration Points
- Generic KVM calls into almost every public symbol in this file for VCPU management and running.
- Companion files provide the specialized subsystems this file sequences together.

## Risks
- The run loop is highly stateful and timing-sensitive: request handling, interrupt masking, SRCU transitions, preemption, tracing, and guest entry all interact.
- The fast-path CSR skip relies on `csr_dirty` being set by every relevant mutator; missing one would produce stale guest state.
- Host/guest swap code has separate NaCl and non-NaCl execution paths.

## Test/Build Signals
- Statistics counters, tracepoints, and explicit exit reasons provide strong runtime signals.
- Errors in exit handling are logged with trap CSR state for debugging.
