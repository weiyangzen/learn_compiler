# Research: sources/linux/tools/testing/selftests/ipc/Makefile

## Purpose

This Makefile builds the IPC selftest program `msgque` and normalizes x86 architecture defines for 32-bit and 64-bit builds.

## Important APIs and Data Structures

- `ARCH` is read from `uname -m` unless supplied by the caller.
- `CFLAGS` gains `CONFIG_X86_32`/`__i386__` or `CONFIG_X86_64`/`__x86_64__` for x86 variants.
- `CFLAGS += $(KHDR_INCLUDES)` adds kernel header include paths.
- `TEST_GEN_PROGS := msgque` declares the generated selftest binary.

## Control Flow

Make normalizes `i.86` and `x86_64` to `x86`, applies matching x86 defines, appends kernel header includes, declares `msgque`, then includes `../lib.mk` for common kselftest build/install/run rules.

## Dependencies

It depends on the top-level selftest `lib.mk`, kernel header include variables, a C compiler, and `msgque.c`.

## Integration Points

The file is consumed by targeted `make -C tools/testing/selftests/ipc` builds and by top-level kselftest orchestration. The `TEST_GEN_PROGS` assignment tells `lib.mk` to compile and install `msgque`.

## Risks

Architecture normalization is narrow and only adjusts x86-specific defines. Changes to `msgque.c` that require extra libraries or headers must be reflected here. Incorrect `KHDR_INCLUDES` propagation can break builds against in-tree headers.

## Test and Build Signals

The primary signal is successful compilation of `msgque` through `make -C tools/testing/selftests/ipc` and successful execution through the kselftest runner on a system with SysV message queues enabled.
