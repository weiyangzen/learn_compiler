# Research: sources/linux/tools/testing/selftests/filesystems/fuse/Makefile

## Purpose
This Makefile builds FUSE filesystem selftests and the helper daemon used by the fusectl test.

## Important APIs/Data Structures
It declares `TEST_GEN_PROGS := fusectl_test` and `TEST_GEN_FILES := fuse_mnt`. It derives FUSE compiler and linker flags from `pkg-config fuse`, falling back to `-D_FILE_OFFSET_BITS=64 -I/usr/include/fuse` and `-lfuse -pthread`.

## Control Flow
`../../lib.mk` provides the normal selftest rules. Target-specific variables add the detected FUSE flags only for the `fuse_mnt` helper.

## Dependencies
It depends on libfuse development headers/libraries, kernel headers, and the kselftest framework.

## Integration Points
`fusectl_test` expects to execute `./fuse_mnt` in the output directory to create a simple FUSE mount.

## Risks
Systems with FUSE3-only pkg-config names or missing `/usr/include/fuse` may fail the helper build. Runtime still depends on `/dev/fuse` and mounted fusectl.

## Test/Build Signals
Successful build emits `fusectl_test` and `fuse_mnt`; runtime skips may occur when fusectl or FUSE daemon setup is unavailable.
