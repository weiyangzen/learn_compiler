# Research: sources/linux/tools/testing/selftests/memfd/Makefile

## Purpose
This Makefile builds the memfd sealing test, FUSE-based race test helpers, and shell wrappers for FUSE and hugetlbfs variants.

## Important APIs/Data Structures
It sets `_FILE_OFFSET_BITS=64`, adds kernel header includes, declares `TEST_GEN_PROGS := memfd_test`, `TEST_PROGS := run_fuse_test.sh run_hugetlbfs_test.sh`, and `TEST_GEN_FILES := fuse_test fuse_mnt`. It discovers FUSE compile/link flags with `pkg-config fuse`, falling back to `/usr/include/fuse` and `-lfuse -pthread`.

## Control Flow
`fuse_mnt.o` receives FUSE CFLAGS. `$(OUTPUT)/fuse_mnt` receives FUSE LDLIBS. `memfd_test` and `fuse_test` link `common.c`, and `EXTRA_CLEAN` removes `common.o`.

## Dependencies
Build depends on memfd UAPI headers, FUSE development headers/libraries, kselftest infrastructure, and a C compiler. Runtime hugetlbfs paths require huge pages and root for allocation adjustments.

## Integration Points
The Makefile ties together normal memfd syscall tests, a FUSE direct-IO race reproducer, and shell wrappers that run normal and hugetlbfs variants.

## Risks
Missing FUSE development files can break `fuse_mnt` even if `memfd_test` builds. `TEST_GEN_FILES` helpers are generated but not standalone kselftest programs; wrappers must invoke them in the right directory.

## Test/Build Signals
Successful build creates `memfd_test`, `fuse_test`, and `fuse_mnt`. Runtime pass is printed by the C programs (`memfd: DONE`, `fuse: DONE`) or wrapper exit status.
