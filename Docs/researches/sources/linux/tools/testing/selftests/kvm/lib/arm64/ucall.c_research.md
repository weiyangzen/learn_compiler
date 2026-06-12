# Research: sources/linux/tools/testing/selftests/kvm/lib/arm64/ucall.c

## Purpose
This file implements ARM64-specific ucall transport for KVM selftests. A guest ucall is delivered to userspace by writing a pointer to a reserved MMIO address.

## Important APIs/data structures
The global `gva_t *ucall_exit_mmio_addr` is written into the guest so ucall code knows where to write. `ucall_arch_init()` maps an unused guest VA to the provided MMIO GPA and records `vm->ucall_mmio_addr`. `ucall_arch_get_ucall()` inspects `struct kvm_run` exits and returns the ucall pointer when the exit matches the configured MMIO address.

## Control flow
During VM setup, `ucall_arch_init()` finds an unused virtual page, maps it to the ucall MMIO GPA, stores the physical address in the VM object, and writes the guest global with the mapped GVA. On vCPU exit, `ucall_arch_get_ucall()` checks for `KVM_EXIT_MMIO` to the configured GPA, validates that it is an 8-byte write, and returns the pointer encoded in `run->mmio.data`.

## Dependencies
The code depends on `vm_unused_gva_gap()`, `virt_map()`, `write_guest_global()`, `struct kvm_run`, and KVM MMIO exit semantics. It includes `kvm_util.h`.

## Integration points
The generic ucall layer calls these arch hooks. ARM64 guest code uses this transport for `GUEST_SYNC`, `GUEST_DONE`, assertions, and unhandled exception reporting.

## Risks
The MMIO GPA must not overlap real guest memory in a way that hides exits. The function rejects reads or unexpected access sizes, so guest-side ucall code and host-side extraction must agree on the 64-bit pointer encoding.

## Test/build signals
Runtime signal is a `KVM_EXIT_MMIO` with matching address and 8-byte write. Tests fail if a guest tries to ucall before initialization or if another MMIO access is mistaken for ucall traffic.
