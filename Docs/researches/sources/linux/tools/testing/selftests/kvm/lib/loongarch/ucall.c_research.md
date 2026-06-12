# Research: sources/linux/tools/testing/selftests/kvm/lib/loongarch/ucall.c

## Purpose
This file implements LoongArch-specific ucall transport for KVM selftests. It delivers guest-to-host messages by causing an MMIO write exit to a reserved GPA.

## Important APIs/data structures
The global `gva_t *ucall_exit_mmio_addr` is guest-visible and per-VM. `ucall_arch_init()` maps an unused guest VA to the ucall MMIO GPA and writes the guest global. `ucall_arch_get_ucall()` examines `struct kvm_run` MMIO exits and extracts the encoded ucall pointer.

## Control flow
During VM initialization, the code finds an unused virtual page, maps it to the provided MMIO GPA, stores the GPA in `vm->ucall_mmio_addr`, and updates the guest global. On vCPU exit, it checks for `KVM_EXIT_MMIO` at that GPA, asserts the access is an 8-byte write, and returns the pointer stored in the MMIO data payload.

## Dependencies
The file depends on generic VM mapping helpers from `kvm_util.h`, LoongArch guest MMIO exit behavior, and the generic ucall layer.

## Integration points
LoongArch guest code uses this ucall channel for synchronization, assertions, and unhandled exception reporting. Generic host-side `get_ucall()` calls this architecture hook.

## Risks
The ucall MMIO GPA must be outside normal RAM or otherwise configured to exit. The pointer width and write length must remain 64-bit to match the extractor.

## Test/build signals
Runtime signal is a matching `KVM_EXIT_MMIO`. Unexpected access type or length fails with a test assertion.
