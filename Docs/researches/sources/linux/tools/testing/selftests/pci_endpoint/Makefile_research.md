# Research: sources/linux/tools/testing/selftests/pci_endpoint/Makefile

## Purpose
Builds the PCI endpoint selftest binary.

## Important APIs/Data Structures
Declares `TEST_GEN_PROGS = pci_endpoint_test`, adds `-O2 -Wl,-no-as-needed -Wall $(KHDR_INCLUDES)` to `CFLAGS`, and links with `-lrt -lpthread -lm`.

## Control Flow
The generic kselftest `lib.mk` compiles `pci_endpoint_test.c` into the generated test program.

## Dependencies
Depends on kernel UAPI header includes, pthread, realtime, math libraries, and the kselftest build framework.

## Integration Points
Connects the PCI endpoint C harness to kselftest discovery and execution.

## Risks
The linked libraries are broader than this source visibly needs, but they match the selftest environment. Missing UAPI headers or endpoint test device support will surface at build or runtime.

## Test/Build Signals
Build success produces `pci_endpoint_test`; runtime results come from `kselftest_harness.h` assertions in the C test.
