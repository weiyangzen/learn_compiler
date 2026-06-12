# Research: sources/linux/arch/arm64/include/asm/stacktrace/nvhe.h

## Purpose
This header defines stacktrace support for KVM’s nVHE hypervisor mode, covering both non-protected and protected (pKVM) unwinding models.

## Important APIs/data structures
The main helper is `kvm_nvhe_unwind_init(struct unwind_state *state, unsigned long fp, unsigned long pc)`. In non-hypervisor builds it also declares shared nVHE per-CPU objects `overflow_stack`, `kvm_stacktrace_info`, the host-visible `kvm_arm_hyp_stack_base`, and the dump entry point `kvm_nvhe_dump_backtrace(unsigned long hyp_offset)`.

## Control flow
`kvm_nvhe_unwind_init()` is simple: it initializes common unwind state and seeds FP/PC. The broader control flow is documented in comments: non-protected nVHE unwinds from EL1 because the host can see HYP memory, while pKVM unwinds in EL2 and copies results into a shared buffer.

## Dependencies
It depends on `asm/stacktrace/common.h` and on KVM nVHE per-CPU declaration machinery.

## Integration points
KVM hypervisor debugging and crash reporting use these definitions. The split on `__KVM_NVHE_HYPERVISOR__` ensures host-side code only sees the declarations that make sense outside protected EL2 code.

## Risks
Protected vs non-protected nVHE have very different memory-visibility assumptions. Mixing them up would either leak protected memory or make stack tracing impossible. The helper itself is small, but it anchors a cross-EL unwinding design.

## Test/build signals
Validation comes from successful HYP backtraces in both conventional nVHE and pKVM modes. Build coverage depends on KVM/nVHE configuration.
