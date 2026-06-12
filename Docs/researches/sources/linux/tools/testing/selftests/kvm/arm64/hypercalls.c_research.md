# Research: sources/linux/tools/testing/selftests/kvm/arm64/hypercalls.c

## Purpose
`hypercalls.c` validates arm64 pseudo-firmware bitmap registers and the guest-visible hypercall masking they control. It checks firmware bitmap register reset/write/reject behavior before VM start, immutability after VM start, disabled hypercalls, enabled hypercalls, and false feature queries.

## Important APIs/data structures
`struct kvm_fw_reg_info` describes each firmware bitmap register, max feature bit, and reset value. `fw_reg_info[]` covers standard, standard hypervisor, vendor hypervisor, and second vendor hypervisor bitmaps. `struct test_hvc_info` lists SMCCC function IDs and feature arguments. `stage` drives guest behavior through `enum test_stage`. `struct st_time` and `steal_time_init()` set up PV time memory for the steal-time hypercall path.

## Control flow
`test_run()` creates a VM, tests firmware registers before VM start, then repeatedly runs the guest. The guest loops over stages and syncs after each. The host advances `stage`, checks post-start register immutability, and recreates the VM for the enabled-feature phase so default firmware bits are restored. Guest HVC calls assert `SMCCC_RET_NOT_SUPPORTED` when features are disabled or false, and non-unsupported returns when enabled.

## Dependencies
The file depends on SMCCC definitions, KVM arm64 register IDs, `kvm_util.h`, and `processor.h`. It uses `vcpu_get_reg()`, `__vcpu_set_reg()`, `vcpu_device_attr_set()`, guest global synchronization, and SMCCC helper `do_smccc()`.

## Integration points
`Makefile.kvm` builds it as `arm64/hypercalls`. It exercises KVM UAPI firmware registers from userspace and the corresponding in-guest SMCCC interface.

## Risks
Firmware bitmap limits are hard-coded and must track UAPI additions. The test assumes post-start writes fail with `EBUSY` and unsupported feature bits fail with `EINVAL`. VM recreation is part of the test logic; failing to sync the new `stage` to the new VM would desynchronize guest expectations.

## Test/build signals
Pass requires all register read/write checks to match expected reset, EINVAL, and EBUSY behavior, and all guest HVC stages to reach `UCALL_SYNC`/`UCALL_DONE` without assertion.
