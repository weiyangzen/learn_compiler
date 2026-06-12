# Research: sources/linux/tools/testing/selftests/kvm/include/memstress.h

## Purpose
Declares reusable infrastructure for memory pressure and dirty-log KVM selftests.

## Important APIs/data structures
`struct memstress_args`, `struct memstress_vcpu_args`, global `memstress_args`, constants for default test memory, per-vCPU memory size, and memslot index. APIs create/destroy VMs, tune write/random behavior, start/join vCPU threads, run guest code, support nested mode, and manage dirty logging bitmaps.

## Control flow
A test creates a VM with per-vCPU memory partitions, starts host vCPU threads, guest code repeatedly accesses assigned pages, and the host collects dirty logs or stops vCPUs.

## Dependencies
Includes `pthread.h` and `kvm_util.h`.

## Integration points
Shared by dirty-log, demand-paging, NUMA, and memory performance tests.

## Risks
Global state limits reentrancy. Large defaults can exhaust memory. Thread pinning and nested mode depend on architecture support.

## Test/build signals
Build validates KVM utility contracts; runtime failures usually indicate memory allocation, dirty logging, or vCPU threading issues.
