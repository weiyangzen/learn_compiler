# Research: sources/linux/tools/testing/selftests/kvm/lib/test_util.c

## Purpose
Collects common host and guest utility routines for KVM selftests: parsing sizes, timing, skip output, backing memory source metadata, sysfs/proc probing, paranoid integer parsing, formatted allocation, guest random numbers, and clocksource discovery.

## Important APIs/Data Structures
- `expect_sigbus_jmpbuf` and `expect_sigbus_handler()` support tests that expect SIGBUS.
- `struct guest_random_state`, `new_guest_random_state()`, and `guest_random_u32()` implement a guest-safe Park-Miller LCG.
- Size/time helpers include `parse_size()`, `timespec_to_ns()`, `timespec_add_ns()`, `timespec_add()`, `timespec_sub()`, `timespec_elapsed()`, and `timespec_div()`.
- Memory backing helpers expose `vm_mem_backing_src_alias()`, `get_backing_src_pagesz()`, `is_backing_src_hugetlb()`, `backing_src_help()`, and `parse_backing_src_type()`.
- Host environment helpers include `thp_configured()`, `get_trans_hugepagesz()`, `is_numa_balancing_enabled()`, `get_def_hugetlb_pagesz()`, `get_run_delay()`, `atoi_paranoid()`, `strdup_printf()`, and `sys_get_cur_clocksource()`.

## Control Flow
Parsing routines validate input aggressively with `TEST_ASSERT`. Backing-source lookup indexes a static alias table and validates the enum count with `_Static_assert`. Hugepage size discovery reads `/sys/kernel/mm/transparent_hugepage/hpage_pmd_size` or `/proc/meminfo`, skipping when hugetlb has no configured pages. Time helpers convert through nanoseconds to keep arithmetic centralized. `sys_get_cur_clocksource()` opens, stats, reads, and returns the current clocksource string.

## Dependencies
Uses libc, syscalls, `/proc`, `/sys`, Linux mmap hugepage flag definitions, and `test_util.h`. It relies on `linux/kernel.h` helpers such as `ARRAY_SIZE` and the KVM selftest assertion/skip macros.

## Integration Points
Memory stress and memslot tests use `parse_size()`, `atoi_*` helpers, backing-source metadata, and timespec math. Architecture helpers use `sys_get_cur_clocksource()` for TSC-based clocksource checks. Many KVM selftests depend on this file for uniform failure and skip behavior.

## Risks
Several helpers read host configuration and can skip or fail depending on kernel configuration, hugepage availability, and sysfs/proc format. `get_run_delay()` assumes `/proc/<tid>/schedstat` can be opened and scanned. `parse_size()` only accepts a single optional scale suffix and asserts on trailing unexpected characters.

## Test/Build Signals
Compile coverage comes from the common selftest library. Runtime signals are precise assertion failures, skip messages for unsupported hugepage configurations, and correct timing output in tests such as memslot performance benchmarks.
