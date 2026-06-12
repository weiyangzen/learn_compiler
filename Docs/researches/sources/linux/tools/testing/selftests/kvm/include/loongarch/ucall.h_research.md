# Research: sources/linux/tools/testing/selftests/kvm/include/loongarch/ucall.h

## Purpose
Provides the LoongArch backend for the common KVM selftest ucall mechanism.

## Important APIs/data structures
`UCALL_EXIT_REASON` is `KVM_EXIT_MMIO`; `ucall_exit_mmio_addr` is a per-VM guest global pointer; `ucall_arch_do_ucall()` writes the ucall guest virtual address through `WRITE_ONCE`.

## Control flow
Common guest ucall code writes a payload pointer to the configured MMIO exit address, causing userspace to receive an MMIO exit and decode the ucall.

## Dependencies
Includes `kvm_util.h` for `gva_t` and KVM exit definitions.

## Integration points
Used by `ucall_common.h` for LoongArch guests and mirrors the AArch64 MMIO-backed ucall design.

## Risks
Host-side direct access to the duplicated guest global is invalid. Missing MMIO setup causes guest ucalls to disappear or exit with the wrong reason.

## Test/build signals
Guest `GUEST_SYNC()` and `GUEST_DONE()` should produce `KVM_EXIT_MMIO`.
