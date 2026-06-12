# Research: sources/linux/tools/testing/selftests/arm64/tags/tags_test.c

## Purpose

`sources/linux/tools/testing/selftests/arm64/tags/tags_test.c` checks that ordinary syscalls tolerate tagged user pointers where the tagged-address ABI permits them.

## Important APIs and Data Structures

Important APIs, data structures, and macros include:
- `main`
- `SHIFT_TAG`
- `SET_TAG`

## Control Flow

The test allocates memory, adds a high-byte tag to the pointer, passes it to representative kernel interfaces, and treats accepted tagged pointers as the expected ABI behavior.

## Dependencies

It depends on kselftest, standard syscall/libc headers, and direct includes <stdio.h>, <stdlib.h>, <unistd.h>, <stdint.h>, <sys/prctl.h>, <sys/utsname.h>, "kselftest.h".

## Integration Points

It is built by the arm64 tags Makefile as `tags_test` and runs as a small targeted kselftest program.

## Risks

Risks include kernel tagged-address ABI changes, architectures or configurations that reject tagged pointers, and insufficient syscall coverage for broader ABI claims.

## Test and Build Signals

Signals include successful `tags_test` build and kselftest PASS/FAIL output for the tagged pointer syscall probes.
