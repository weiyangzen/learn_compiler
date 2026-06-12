# Research: sources/linux/tools/testing/selftests/kvm/kvm_create_max_vcpus.c

## Purpose
This selftest validates KVM's advertised vCPU creation limits. It checks `KVM_CAP_MAX_VCPUS` and `KVM_CAP_MAX_VCPU_ID`, then tries to create the maximum supported number of vCPUs both at low IDs and, when possible, at the highest valid ID range.

## Important APIs/data structures
The key local API is `test_vcpu_creation(int first_vcpu_id, int num_vcpus)`, which creates a barebones VM and calls `__vm_vcpu_add()` for each requested ID. `main()` uses `kvm_check_cap()`, `kvm_set_files_rlimit()`, `vm_create_barebones()`, and `kvm_vm_free()`. The test depends on `TEST_ASSERT` to treat failed creation or inconsistent capability values as failures.

## Control flow
Startup reads KVM's maximum vCPU count and maximum vCPU ID. If `KVM_CAP_MAX_VCPU_ID` is unavailable, the test follows the documented legacy behavior and treats `KVM_CAP_MAX_VCPUS` as the maximum ID. It asserts that the ID limit is not smaller than the count limit, creates vCPUs `0..max_vcpus-1`, and, if the ID space is larger than the count, creates another VM with `max_vcpus` vCPUs packed at the top of the ID range.

## Dependencies
The file depends on the KVM selftest utility layer in `kvm_util.h`, generic assertion/logging helpers in `test_util.h`, and UAPI constants from `linux/kvm.h` and `asm/kvm.h`.

## Integration points
This is a standalone executable selftest. It directly exercises the lower-level vCPU creation helper rather than higher-level VM constructors so sparse vCPU IDs can be tested.

## Risks
The test can be limited by process file descriptor limits, so it explicitly raises `RLIMIT_NOFILE`. It assumes the capability values are trustworthy enough to allocate and create all advertised vCPUs, which can make the test heavy on hosts with large limits.

## Test/build signals
Successful execution prints the two capability values and completes both creation loops without assertion. Build requires the KVM selftest common library and a working `/dev/kvm`; failures usually appear as ioctl assertion failures or skipped access to KVM.
