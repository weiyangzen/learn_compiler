# Research: sources/linux/arch/riscv/kvm/tlb.c

## Purpose
Implements local and remote guest TLB/fence operations for RISC-V KVM, including hfence variants, queueing for remote VCPUs, and VMID-change sanitation.

## Important APIs/Data Structures
- Local flush primitives: `kvm_riscv_local_hfence_*`, `kvm_riscv_local_tlb_sanitize()`.
- Deferred-processing helpers: `kvm_riscv_fence_i_process()`, `tlb_flush_process()`, `hfence_vvma_all_process()`, `hfence_process()`.
- Queue helpers: `vcpu_hfence_enqueue()` / `dequeue()`.
- Remote request front-end: `kvm_riscv_fence_i()`, `kvm_riscv_hfence_*()`, `kvm_arch_flush_remote_tlbs_range()`.

## Control Flow
- Local helpers choose between `HFENCE_*` and `HINVAL_*` sequences depending on `SVINVAL` support and page-count thresholds.
- `kvm_riscv_local_tlb_sanitize()` flushes stale VMID-tagged entries when a VCPU changes host CPU and optionally flushes VS-stage entries for the Andes quirk.
- Remote requests enqueue fine-grained hfence metadata into per-VCPU ring buffers when possible, else fall back to broader request types.
- On VCPU request handling, `kvm_riscv_hfence_process()` drains the queue and executes the requested fences locally or via NaCl shared memory.

## Dependencies
- Uses VMID state, NaCl helpers, PMU accounting helpers, and KVM request infrastructure.
- Called from `gstage.c`, `mmu.c`, and `vcpu.c`.

## Integration Points
- G-stage mapping/unmapping uses these helpers to keep guest translations coherent.
- VCPU request processing in `vcpu.c` drives the deferred fence execution path.

## Risks
- The per-VCPU hfence queue is bounded; fallback request selection must stay conservative enough to preserve correctness.
- Several helpers temporarily manipulate `HGATP`; any interrupt or ordering mistake in those sequences could affect unrelated guest state.

## Test/Build Signals
- Runtime behavior is observable through correct remote invalidation and lack of stale translations after memslot or mapping changes.
- PMU firmware counters are incremented for several fence classes, giving indirect observability.
