# Research: sources/linux/tools/testing/selftests/kvm/include/riscv/ucall.h

## Purpose
Provides the RISC-V backend for common KVM selftest ucalls using an experimental SBI extension.

## Important APIs/data structures
`UCALL_EXIT_REASON` is `KVM_EXIT_RISCV_SBI`; `ucall_arch_init()` is a no-op; `ucall_arch_do_ucall()` invokes `sbi_ecall()` with `KVM_RISCV_SELFTESTS_SBI_EXT` and `KVM_RISCV_SELFTESTS_SBI_UCALL`.

## Control flow
Common guest ucall code passes the ucall payload address as SBI argument 0, causing KVM to exit to userspace with an SBI exit.

## Dependencies
Includes `processor.h` and `sbi.h`.

## Integration points
Bridges `ucall_common.h` to the RISC-V KVM SBI exit ABI.

## Risks
Requires KVM support for the selftest SBI extension. Unlike MMIO ucalls, no MMIO GPA initialization is needed.

## Test/build signals
Guest sync/assert/done paths should produce `KVM_EXIT_RISCV_SBI`.
