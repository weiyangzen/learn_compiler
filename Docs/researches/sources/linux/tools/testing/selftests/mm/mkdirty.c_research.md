# Research: sources/linux/tools/testing/selftests/mm/mkdirty.c

## Purpose
This test ensures kernel paths that mark PTEs or PMDs dirty do not accidentally make read-only VMAs writable. It targets ptrace-style writes, page migration, PTE-mapped THPs, and userfaultfd copy into read-only mappings.

## Important APIs/data structures
Global state tracks base page size, THP size, `/proc/self/mem`, `/proc/self/pagemap`, and a `sigjmp_buf`. Important helpers are `do_test_write_sigsegv()` for verifying writes still fault, `mmap_thp_range()` for aligned THP mappings, and individual scenario functions for ptrace, migration, THP split, and UFFDIO_COPY.

## Control flow
`main()` detects THP size, opens proc fds, sets the kselftest plan, and runs baseline plus optional THP and userfaultfd tests. Each scenario creates a read-only or later-read-only mapping, triggers a kernel path that may set dirty bits, then calls `do_test_write_sigsegv()` to prove a user write still SIGSEGVs and leaves memory unchanged.

## Dependencies
The file depends on `/proc/self/mem`, `/proc/self/pagemap`, `vm_util.h`, `read_pmd_pagesize()`, `pagemap_is_populated()`, `mbind` via `__NR_mbind`, and optional `__NR_userfaultfd` with UFFD ioctls.

## Integration points
It is a standalone kselftest binary. It integrates several mm subsystems around one invariant: dirty tracking must not imply writable permissions in read-only VMAs.

## Risks
Some paths are feature-dependent and can skip, especially THP allocation and page migration. `/proc/self/mem` and userfaultfd can be restricted by policy. Signal handling must be restored after each write-protection probe.

## Test/build signals
The baseline plan has two tests, plus three THP tests when PMD page size is detected and one userfaultfd test when the syscall is available. Pass means SIGSEGV occurred and original content remained unchanged.
