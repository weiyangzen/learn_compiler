# Research: sources/linux/tools/testing/selftests/kvm/include/arm64/ucall.h

## Purpose
Provides the AArch64 backend for guest-to-host `ucall` signaling in KVM selftests.

## Important APIs/data structures
`UCALL_EXIT_REASON` is `KVM_EXIT_MMIO`; `ucall_exit_mmio_addr` is a guest global pointer; `ucall_arch_do_ucall(gva_t uc)` writes the ucall payload address through `WRITE_ONCE`.

## Control flow
Common ucall code prepares a `struct ucall`, then invokes `ucall_arch_do_ucall()`. The guest write to the configured MMIO address causes KVM to exit to userspace, where common ucall parsing retrieves the payload.

## Dependencies
Includes `kvm_util.h` for address types and KVM exit definitions.

## Integration points
Included by `ucall_common.h` through architecture include paths; shares the common ucall ABI while using AArch64 MMIO as the exit mechanism.

## Risks
Host code must not directly read the guest global because each VM owns duplicated guest data. Incorrect MMIO address setup produces missing or wrong ucall exits.

## Test/build signals
Tests should observe `KVM_EXIT_MMIO` when guests call `GUEST_SYNC()`, `GUEST_DONE()`, or `GUEST_ASSERT()`.
