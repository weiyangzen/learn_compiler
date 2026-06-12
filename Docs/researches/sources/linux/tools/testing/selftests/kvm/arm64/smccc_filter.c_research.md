# Research: sources/linux/tools/testing/selftests/kvm/arm64/smccc_filter.c

## Purpose
This selftest exercises the arm64 SMCCC filter UAPI. It verifies KVM rejects invalid filter descriptions, protects reserved SMCCC architecture ranges from filtering, rejects overlaps, and implements `DENY` and `FWD_TO_USER` actions for guest HVC/SMC calls.

## Important APIs/Data Structures
- `enum smccc_conduit` selects `HVC_INSN` or `SMC_INSN`.
- `struct kvm_smccc_filter` is populated by `__set_smccc_filter()` with `base`, `nr_functions`, and `action`.
- `KVM_ARM_VM_SMCCC_CTRL` and `KVM_ARM_VM_SMCCC_FILTER` are used through KVM device-attribute helpers.
- PSCI constants such as `PSCI_0_2_FN_PSCI_VERSION` and `PSCI_0_2_FN64_CPU_ON` provide filter target functions.

## Control Flow
`main()` first checks that the VM advertises the SMCCC filter attribute. It then runs validation tests for nonzero padding, zero function count, range overflow, reserved actions, reserved architecture ranges, and duplicate filters. `setup_vm()` creates a one-vCPU VM and enables in-kernel PSCI 0.2 so filter behavior is isolated from unsupported PSCI handling. Action tests run `guest_main()` with HVC or SMC depending on whether the test may execute at EL2. Denied calls must return `SMCCC_RET_NOT_SUPPORTED`; forwarded calls must exit with `KVM_EXIT_HYPERCALL` and the expected SMC flag.

## Dependencies
The file uses Linux SMCCC and PSCI constants, arm64 selftest processor helpers, KVM VM/vCPU setup helpers, and ucall synchronization. `test_runs_at_el2()` depends on `KVM_ARM_PREFERRED_TARGET` feature bits to decide whether SMC can be attempted.

## Integration Points
The main integration surface is the VM device attribute set/get path for `KVM_ARM_VM_SMCCC_FILTER`. Guest calls use `smccc_smc()` or `smccc_hvc()` and host checks inspect `vcpu->run->hypercall`. The filter action semantics are tied to KVM's SMCCC emulation and hypercall exit path.

## Risks
Conduit selection is environment-sensitive: non-EL2 guests only test HVC, while EL2-capable guests test both. Reserved range expectations depend on the kernel's SMCCC UAPI policy. The test intentionally creates many short-lived VMs; missed `kvm_vm_free()` calls would hide resource leaks, but the file frees VMs in most validation paths.

## Test/Build Signals
Unsupported kernels skip via `TEST_REQUIRE(kvm_supports_smccc_filter())`. Expected failures assert specific `errno` values such as `EINVAL` and `EEXIST`. Functional success is the correct SMCCC return value or `KVM_EXIT_HYPERCALL` metadata.
