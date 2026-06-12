# Research: sources/linux/tools/testing/selftests/kvm/lib/riscv/ucall.c

## Purpose
This file implements RISC-V-specific ucall extraction for KVM selftests. RISC-V guests signal userspace through a private selftest SBI extension instead of MMIO.

## Important APIs/data structures
The exported API is `ucall_arch_get_ucall(struct kvm_vcpu *vcpu)`. It inspects `struct kvm_run` fields for `KVM_EXIT_RISCV_SBI`, `extension_id`, `function_id`, and SBI argument registers.

## Control flow
On vCPU exit, the function checks for a RISC-V SBI exit with `KVM_RISCV_SELFTESTS_SBI_EXT`. For `KVM_RISCV_SELFTESTS_SBI_UCALL`, it returns the ucall pointer from `args[0]`. For `KVM_RISCV_SELFTESTS_SBI_UNEXP`, it dumps the vCPU and fails the test as an unexpected trap. Other SBI exits are ignored.

## Dependencies
The file depends on Linux KVM RISC-V SBI exit definitions, selftest SBI constants from `sbi.h`, `processor.h` for vCPU dumping, and `kvm_util.h`.

## Integration points
Generic `get_ucall()` routes through this function. RISC-V guest code emits selftest SBI calls through `sbi_ecall()` in the processor support file.

## Risks
Only the private selftest SBI extension is recognized. Unexpected-trap handling fails immediately, so tests that intentionally exercise trap exits must install handlers instead of relying on the default trap path.

## Test/build signals
Runtime signal is `KVM_EXIT_RISCV_SBI` with the expected extension/function IDs. Unexpected trap failures include a vCPU register dump before assertion.
