# Research: sources/linux/tools/testing/selftests/kvm/memslot_perf_test.c

## Purpose
Benchmarks KVM memslot performance across mapping, unmapping, moving active/inactive slots, and host/guest read-write synchronization patterns.

## Important APIs/Data Structures
- `struct vm_data` captures VM/vCPU, thread, slot count, page layout, HVA slots, and expected MMIO range.
- `struct sync_area` is guest-visible shared memory containing page size, start/exit/sync flags, and move-area pointer.
- Guest workloads are `guest_code_test_memslot_map()`, `guest_code_test_memslot_unmap()`, `guest_code_test_memslot_move()`, and `guest_code_test_memslot_rw()`.
- Host loop helpers include `test_memslot_map_loop()`, `test_memslot_unmap_loop()`, `test_memslot_unmap_loop_chunked()`, `test_memslot_move_loop()`, and `test_memslot_rw_loop()`.
- Test metadata is stored in `struct test_data tests[]`; arguments in `struct test_args`; results in `struct test_result`.

## Control Flow
The benchmark validates page-size assumptions, parses options, and iterates selected tests/runs. `prepare_vm()` creates a VM, divides the memory range across many memslots, allocates physical pages, records HVAs, maps guest virtual memory, and initializes the sync area. A vCPU thread runs the selected guest workload and communicates with host loops using atomic flags or ucalls. Host loops measure repeated memslot operations or madvise unmaps until the time budget expires, then signal guest exit and record setup and iteration timings.

## Dependencies
Includes pthreads, semaphores, C11 atomics, Linux sizes, KVM utilities, processor helpers, and ucall support. On x86, it can disable the slot-zap quirk with `KVM_CAP_DISABLE_QUIRKS2`.

## Integration Points
Exercises KVM userspace memory region add, move, and mapping behavior through the common selftest VM APIs. It also uses guest ucall startup synchronization and validates MMIO exits for active memslot moves.

## Risks
Benchmark results are sensitive to host load, timer duration, page size, slot count, and optional debug verification. The slot layout must be compatible with host and guest page-size alignment, or tests report a lower max slot cap. Active move tests intentionally allow MMIO exits in a bounded GPA range.

## Test/Build Signals
Build requires atomic bools to be lock-free. Runtime output reports slot setup time, iteration count, average iteration time, best runtime, and best whole-area slot setup time. Unsupported page sizes or invalid slot counts cause early failure or advisory output.
