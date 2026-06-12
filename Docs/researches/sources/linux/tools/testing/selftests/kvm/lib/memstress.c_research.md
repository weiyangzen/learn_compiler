# Research: sources/linux/tools/testing/selftests/kvm/lib/memstress.c

## Purpose
This file implements a reusable memory-stress workload for KVM selftests. It creates VMs with test memory regions, partitions or shares memory across vCPUs, runs guest loops that read/write pages, manages vCPU worker threads, and wraps dirty-log operations.

## Important APIs/data structures
Global `struct memstress_args memstress_args` carries shared guest/host workload state. `struct vcpu_thread` tracks host pthread state for each vCPU. Important APIs include `memstress_guest_code()`, `memstress_setup_vcpus()`, `memstress_create_vm()`, `memstress_destroy_vm()`, setters for write percentage and random access, weak nested-VM hooks, `memstress_start_vcpu_threads()`, `memstress_join_vcpu_threads()`, dirty logging helpers, and bitmap allocation/free helpers.

## Control flow
The guest code initializes a per-vCPU random state, validates its argument slot, touches the shared args structure, then repeatedly accesses each assigned page sequentially or randomly, writing according to `write_percent`, and exits to userspace with `GUEST_SYNC`. VM creation sizes guest memory, creates vCPUs, chooses a top-of-GPA test region, adds one or more backing-source memslots, maps the region at a fixed guest VA, sets up per-vCPU ranges, optionally configures nested execution, and syncs global args. Host vCPU threads optionally pin to physical CPUs, wait until all threads are running, then call the test-provided thread function.

## Dependencies
The file depends on `kvm_util.h`, `memstress.h`, `processor.h`, `ucall_common.h`, pthreads, Linux bitmap helpers, guest random helpers, memory backing helpers, and optional architecture-provided nested hooks.

## Integration points
Demand paging, dirty logging, page-table, NUMA, and memory-management tests can reuse this workload instead of open-coding VM/memslot/vCPU setup. Dirty-log helpers call generic KVM utility APIs on the configured memslots.

## Risks
Memory sizing must align to host and guest page sizes and divide evenly across slots. The start barrier is a busy-wait. Nested operation is only available when an architecture overrides the weak hooks; otherwise it skips.

## Test/build signals
Runtime logs identify guest mode, GPA test range, per-vCPU ranges, and nested configuration. Passing workloads should repeatedly observe `GUEST_SYNC`; dirty-log users validate bitmaps returned by the helper calls.
