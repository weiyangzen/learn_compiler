# Research: sources/linux/tools/testing/selftests/dmabuf-heaps/Makefile

## Purpose
Builds the dma-buf heaps selftest binary.

## Important APIs/Data Structures
Sets CFLAGS to static O3 no-as-needed warnings plus kernel header includes, declares TEST_GEN_PROGS = dmabuf-heap, and includes ../lib.mk.

## Control Flow
lib.mk compiles dmabuf-heap.c into the generated test program.

## Dependencies
Depends on Linux dma-buf/dma-heap/drm UAPI headers and static-link capable toolchain/libraries.

## Integration Points
Exposes dmabuf-heap to the dmabuf-heaps kselftest suite.

## Risks
Static linking can fail on toolchains lacking static libc or DRM-related header availability.

## Test/Build Signals
Successful make produces the dmabuf-heap binary for runtime testing.
