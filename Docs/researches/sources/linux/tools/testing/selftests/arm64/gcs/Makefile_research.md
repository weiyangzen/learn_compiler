# Research: sources/linux/tools/testing/selftests/arm64/gcs/Makefile

## Purpose
Build recipe for the arm64 Guarded Control Stack selftests. It generates C and assembly test programs while deliberately avoiding normal libc/toolchain interactions for tests that need precise GCS behavior.

## Important APIs/Data Structures
Defines `TEST_GEN_PROGS := basic-gcs libc-gcs gcs-locking gcs-stress gcspushm gcsstr` and `TEST_GEN_PROGS_EXTENDED := gcs-stress-thread`. Adds `LDLIBS += -lpthread`. Custom rules build `basic-gcs` with nolibc/static/freestanding flags and build assembly-only binaries with `-nostdlib`.

## Control Flow
Make includes `../../lib.mk`, then overrides selected targets with explicit compiler/linker invocations. There is no runtime flow in this file.

## Dependencies
Depends on kselftest `lib.mk`, nolibc headers under `tools/include/nolibc`, generated/user headers under `usr/include`, and an arm64 compiler/assembler.

## Integration Points
Controls how every listed GCS executable is built and installed by kselftest. The special nolibc/no-libc build modes are part of the test design, not incidental optimization.

## Risks
Changing build flags can introduce dynamic linker or unwinder behavior that masks or corrupts GCS state. `gcs-stress` depends on the extended `gcs-stress-thread` binary being present at runtime.

## Test/Build Signals
Successful `make` creates all `TEST_GEN_PROGS` and the extended helper. Link failures often indicate missing nolibc include paths, unsupported assembler instructions, or pthread linkage issues.
