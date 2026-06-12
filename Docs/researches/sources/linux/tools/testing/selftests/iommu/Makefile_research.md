# Research: sources/linux/tools/testing/selftests/iommu/Makefile

## Purpose

This Makefile builds the IOMMU selftest helper programs `iommufd` and `iommufd_fail_nth` under the kselftest framework.

## Important APIs and Data Structures

- `CFLAGS += -Wall -O2 -Wno-unused-function` sets warning, optimization, and local warning suppression flags.
- `CFLAGS += $(KHDR_INCLUDES)` adds generated or installed kernel header include paths.
- `LDLIBS += -lcap` links libcap.
- `TEST_GEN_PROGS += iommufd` and `TEST_GEN_PROGS += iommufd_fail_nth` declare generated test binaries.
- `include ../lib.mk` imports common kselftest rules.

## Control Flow

Kselftest make evaluation applies the local compiler/linker flags, declares the two generated programs, and delegates the actual build/install/run mechanics to `../lib.mk`.

## Dependencies

The Makefile depends on the local IOMMU selftest C sources for `iommufd` and `iommufd_fail_nth`, kernel headers provided through `KHDR_INCLUDES`, a C compiler, libcap development files, and the kselftest `lib.mk`.

## Integration Points

It integrates IOMMUFD test binaries into the selftests build tree. The use of `KHDR_INCLUDES` connects the tests to the kernel UAPI headers, and `-lcap` connects them to capability management needed by the test programs.

## Risks

Missing libcap headers/libraries or kernel header include paths will break the build. The warning suppression for unused functions suggests shared helper code may be included in multiple test binaries; removing it could turn benign helper layout into noisy builds depending on compiler flags.

## Test/Build Signals

Successful build produces `iommufd` and `iommufd_fail_nth` as generated programs. Build failures will usually point to missing capabilities library support, unavailable kernel headers, or source-level compile issues in the corresponding test programs.
