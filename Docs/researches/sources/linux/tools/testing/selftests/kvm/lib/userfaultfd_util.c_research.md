# Research: sources/linux/tools/testing/selftests/kvm/lib/userfaultfd_util.c

## Purpose
Provides userfaultfd setup and teardown helpers for KVM selftests that demand-page guest backing memory through one or more reader threads.

## Important APIs/Data Structures
- `uffd_setup_demand_paging()` creates a userfaultfd, registers an HVA range in missing or minor mode, starts reader threads, and returns `struct uffd_desc`.
- `uffd_stop_demand_paging()` signals the readers, joins threads, closes file descriptors, and frees descriptor state.
- `uffd_handler_thread_fn()` is the per-reader epoll loop.
- `struct uffd_reader_args` and `struct uffd_desc` are defined in the paired header and carry the fd, mode, delay, handler, pipe, and thread arrays.

## Control Flow
Setup allocates descriptor arrays, chooses expected ioctls based on missing versus minor mode, opens userfaultfd nonblocking, negotiates `UFFD_API`, registers the range, creates a pipe per reader, and starts each pthread. Each reader epolls both the userfaultfd and its stop pipe. Page-fault events are optionally delayed and then passed to the caller-provided handler. Teardown writes one byte to each pipe, joins threads, closes descriptors, and frees all allocations.

## Dependencies
Compiled only when `__NR_userfaultfd` exists. Depends on Linux `userfaultfd.h`, epoll, pthreads, syscalls, KVM selftest assertions, `memstress.h`, and a caller-supplied `uffd_handler_t`.

## Integration Points
Demand-paging and memory-stress style tests use this utility to resolve guest faults while vCPUs are running. It coordinates with memstress debug macros for per-page and per-vCPU progress logging.

## Risks
Requires host kernel userfaultfd support and permissions. Reader threads assert on epoll/read anomalies, so transient fd misuse is fatal. Minor fault mode requires the backing memory to be pre-populated through an alias by the caller; this file only selects `UFFDIO_CONTINUE` as expected support.

## Test/Build Signals
Build signal depends on syscall availability. Runtime signals include successful `UFFDIO_API` and `UFFDIO_REGISTER`, expected ioctl bits, reader creation messages, and final pages-per-second debug output.
