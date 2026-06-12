# Research: sources/linux/tools/testing/selftests/kvm/kvm_page_table_test.c

## Purpose
This selftest stresses KVM's guest page-table and secondary MMU behavior while mappings are created, dirtied, split, and coalesced. It is intended to catch invalid TLB/page-table transitions, especially around hugepage mappings and dirty logging.

## Important APIs/data structures
`enum test_stage` defines the guest access phases: before mappings, create mappings, update mappings, and adjust mappings. `struct test_args` is shared with the guest and carries VM pointer, guest test VA, page sizes, page counts, backing type, and vCPU pointers. `struct test_params` carries command-line selected GPA offset, memory size, and backing source. Important functions include `guest_code()`, `vcpu_worker()`, `pre_init_before_test()`, `vcpus_complete_new_stage()`, and `run_test()`.

## Control flow
`main()` enables default guest modes, parses `-p`, `-m`, `-b`, `-v`, and `-s`, then runs `run_test()` for each enabled mode. VM setup allocates vCPUs, adds a test memslot with the requested backing source, maps the test VA to the selected GPA, exports `test_args`, and initializes semaphores. Each vCPU thread waits for a stage notification, runs the guest until `GUEST_SYNC`, and signals completion. The host first starts all vCPUs in the idle stage, then runs mapping creation, enables dirty logging for the update stage, disables dirty logging for the adjustment stage, and tears down threads and semaphores.

## Dependencies
The file depends on pthreads and POSIX semaphores, KVM selftest VM utilities, guest mode enumeration, backing-source helpers, and ucall synchronization. It uses `READ_ONCE`, `GUEST_SYNC`, `vm_mem_region_set_flags()`, `virt_map()`, and `sync_global_to_guest()`.

## Integration points
It integrates with the generic guest-mode matrix via `for_each_guest_mode()`, memory backing selection via `parse_backing_src_type()`, and KVM dirty logging through memslot flag changes. The guest code is installed through `__vm_create_with_vcpus()`.

## Risks
Large memory sizes and hugepage backing require host configuration outside the test. The shared `guest_test_stage` and semaphore protocol must stay in sync; missing a post or unexpected ucall exit fails the run. Low physical offsets can conflict with loaded test code, as documented in help text.

## Test/build signals
Useful runtime signals are per-stage total execution times and per-vCPU debug timing. Passing requires each vCPU to exit through `UCALL_SYNC` at every stage. Build requires pthread/semaphore support and the KVM selftest framework.
