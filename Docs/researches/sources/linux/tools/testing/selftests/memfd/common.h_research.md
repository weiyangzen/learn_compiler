# Research: sources/linux/tools/testing/selftests/memfd/common.h

## Purpose
This header declares the shared memfd test utilities and the hugetlbfs mode flag used by normal and FUSE memfd tests.

## Important APIs/Data Structures
It declares `extern int hugetlbfs_test`, `unsigned long default_huge_page_size(void)`, and `int sys_memfd_create(const char *name, unsigned int flags)`.

## Control Flow
The header has no executable flow. It defines the interface that lets callers request memfd creation without duplicating syscall or hugetlb flag handling.

## Dependencies
It has no includes of its own and relies on including source files for required types such as `unsigned int` and `unsigned long`.

## Integration Points
`memfd_test.c` and `fuse_test.c` use this header, while `common.c` provides the implementation. The Makefile links `common.c` into both binaries.

## Risks
The minimal header does not include feature-test or kernel headers, so incorrect include ordering in new callers could break compilation. The global flag is mutable and not thread-scoped.

## Test/Build Signals
Compilation of the memfd binaries validates the declarations. There is no standalone runtime signal for this header.
