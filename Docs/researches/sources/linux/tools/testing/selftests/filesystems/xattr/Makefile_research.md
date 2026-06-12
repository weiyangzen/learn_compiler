# Research: sources/linux/tools/testing/selftests/filesystems/xattr/Makefile

## Purpose
Builds the filesystem xattr selftest binaries that cover socket and sockfs extended attribute behavior.

## Important APIs/Data Structures
Sets `CFLAGS += $(KHDR_INCLUDES)` and declares `TEST_GEN_PROGS := xattr_socket_test xattr_sockfs_test xattr_socket_types_test`.

## Control Flow
Delegates actual compile, install, and clean behavior to `../../lib.mk` after declaring generated test programs.

## Dependencies
Depends on kselftest make infrastructure and kernel UAPI headers through `KHDR_INCLUDES`.

## Integration Points
This file integrates the xattr tests into the `tools/testing/selftests/filesystems` kselftest target.

## Risks
No per-test LDLIBS are specified; the C files must remain self-contained against libc and kernel headers.

## Test/Build Signals
`make` should produce the three listed executables; kselftest will run those generated programs.
