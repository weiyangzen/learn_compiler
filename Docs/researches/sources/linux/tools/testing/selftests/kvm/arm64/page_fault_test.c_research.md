# Research: sources/linux/tools/testing/selftests/kvm/arm64/page_fault_test.c

## Purpose
`page_fault_test.c` tests arm64 KVM stage-2 fault handling across combinations of guest access type, backing source, userfaultfd, dirty logging, read-only memslots, access-flag updates, and no-syndrome instructions. It verifies that KVM chooses the expected handling path and records expected events.

## Important APIs/data structures
`struct test_desc` is the central scenario descriptor: it names the test, lists guest prepare/check callbacks, selects a guest access function, configures UFFD handlers, abort/MMIO/failure handlers, memslot flags, skip state, and expected event counters. `struct test_params` pairs a backing source with a descriptor. Guest access functions include `guest_read64()`, `guest_write64()`, `guest_cas()`, `guest_at()`, `guest_dc_zva()`, `guest_ld_preidx()`, `guest_st_preidx()`, and `guest_exec()`. Host orchestration functions include `setup_memslots()`, `setup_gva_maps()`, `setup_uffd()`, `handle_cmd()`, `vcpu_run_loop()`, `run_test()`, and `for_each_test_and_guest_mode()`.

## Control flow
`main()` parses guest mode and backing source, then iterates over the generated `tests[]` descriptors and all selected guest modes. For each case, `run_test()` creates a VM, installs code/data/page-table/test-data memslots, loads the test binary and tiny executable payload, maps `TEST_GVA` and a guest mapping to its PTE, configures UFFD and abort handlers, and runs the vCPU. Guest code runs prepare callbacks, syncs host memory-mark commands, performs the selected access, runs guest checks, and exits. The host loop handles sync commands, MMIO exits, failed `KVM_RUN`, UFFD faults, dirty-log checks, and final event-count assertions.

## Dependencies
The file depends on `test_util.h`, `kvm_util.h`, `processor.h`, `guest_modes.h`, `userfaultfd_util.h`, Linux bitmap/fcntl support, KVM memslot flags, dirty-log UAPI, and userfaultfd missing-page mode. Some guest access paths require LSE atomics or DC ZVA support and self-skip through prepare callbacks.

## Integration points
`Makefile.kvm` builds it as `arm64/page_fault_test`. It integrates KVM selftest VM construction, guest mode iteration, UFFD demand paging, dirty logging, read-only memslots, and guest exception handlers in a single scenario matrix.

## Risks
The matrix is dense and macro-generated, so changing one descriptor macro affects many cases. No-syndrome instructions intentionally expect `ENOSYS` in read-only paths. Access-flag behavior is hardware-dependent and gated with HAFDBS checks. UFFD event counts are updated from handler threads and protected by a mutex; incorrect teardown order can lose counts.

## Test/build signals
Pass requires expected event counts for each non-skipped scenario: UFFD fault counts, MMIO exit counts, and failed `KVM_RUN` counts. Dirty-log checks must show expected writes for data and S1PTW pages. Runtime debug output prints the current test, guest mode, and backing source.
