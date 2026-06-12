# Research: sources/linux/tools/testing/selftests/kvm/kvm_binary_stats_test.c

## Purpose
Validates KVM's fd-based binary statistics ABI for VM and vCPU stats files.

## Important APIs/data structures
`stats_test(int stats_fd)` reads `struct kvm_stats_header`, descriptor names/flags/sizes, bulk data, and per-stat data. Defaults `DEFAULT_NUM_VM` and `DEFAULT_NUM_VCPU` size the created test matrix.

## Control flow
`main()` checks `KVM_CAP_BINARY_STATS_FD`, creates multiple barebones VMs and vCPUs, opens stats fds, duplicates some fds, validates descriptor/data layout and values, frees the VM, then validates stats fds still work after direct VM references are closed.

## Dependencies
Includes `test_util.h`, `kvm_util.h`, KVM UAPI headers, fcntl, stdio, stdlib, string, and errno.

## Integration points
Uses common stats helpers `read_stats_header()`, `read_stats_descriptors()`, `get_stats_descriptor()`, `read_stat_data()`, `vm_get_stats_fd()`, `vcpu_get_stats_fd()`, and `kvm_dup()`.

## Risks
The test depends on ABI layout invariants: non-overlapping descriptor/data blocks, valid name sizes, type/unit/base bounds, and correct data sizes. It intentionally closes fds in `stats_test()`.

## Test/build signals
Skips without `KVM_CAP_BINARY_STATS_FD`; kselftest plan reports one pass per VM.
