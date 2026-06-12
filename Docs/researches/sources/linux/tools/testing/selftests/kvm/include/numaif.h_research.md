# Research: sources/linux/tools/testing/selftests/kvm/include/numaif.h

## Purpose
Provides direct NUMA syscall wrappers and small probes for KVM selftests without requiring libnuma.

## Important APIs/data structures
`KVM_SYSCALL_DEFINE()` wrappers for `get_mempolicy`, `set_mempolicy`, `set_mempolicy_home_node`, `migrate_pages`, `move_pages`, and `mbind`; `get_max_numa_node()`, `is_numa_available()`, and `is_multi_numa_node_system()`.

## Control flow
Tests call availability helpers, which probe sysfs node directories and `get_mempolicy()`, then use syscall wrappers for memory placement or migration.

## Dependencies
Includes `dirent.h`, `linux/mempolicy.h`, and `kvm_syscalls.h`.

## Integration points
Used by memory backing and NUMA balancing tests that need host memory policy control.

## Risks
Capability restrictions can make NUMA syscalls return `EPERM`; the helper treats that as unavailable. Sysfs parsing assumes `nodeN` directory names.

## Test/build signals
Compile requires syscall numbers and mempolicy UAPI; runtime skip conditions depend on kernel NUMA support and privileges.
