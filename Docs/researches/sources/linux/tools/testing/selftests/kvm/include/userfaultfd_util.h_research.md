# Research: sources/linux/tools/testing/selftests/kvm/include/userfaultfd_util.h

## Purpose
Declares userfaultfd demand-paging helpers for KVM memory tests.

## Important APIs/data structures
`uffd_handler_t`, `struct uffd_reader_args`, `struct uffd_desc`, `uffd_setup_demand_paging()`, `uffd_stop_demand_paging()`, and debug macros `PER_PAGE_DEBUG`/`PER_VCPU_DEBUG`.

## Control flow
Tests register a host virtual range with userfaultfd, spawn one or more reader threads, handle page-fault messages through a callback, then stop readers through pipes and cleanup.

## Dependencies
Includes time, pthreads, `linux/userfaultfd.h`, and `test_util.h`.

## Integration points
Used by demand paging and dirty-log stress tests alongside `memstress.h` and KVM memory utilities.

## Risks
Reader thread shutdown depends on pipe signaling. Handler callbacks must be safe under concurrent faults and optional delays.

## Test/build signals
Requires userfaultfd kernel support and permissions; runtime failures often indicate registration, missing mode support, or handler errors.
