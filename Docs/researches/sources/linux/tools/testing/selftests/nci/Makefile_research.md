# Research: sources/linux/tools/testing/selftests/nci/Makefile

## Purpose
This Makefile wires the NFC Controller Interface selftest into kselftest. It builds the `nci_dev` test binary and links it with pthread support for the helper threads used to emulate a virtual NCI controller.

## Important APIs/Data Structures
The key make variables are `CFLAGS`, `LDFLAGS`, and `TEST_GEN_PROGS`. `TEST_GEN_PROGS := nci_dev` declares the generated executable consumed by the kselftest framework. `CFLAGS` adds `-Wl,-no-as-needed -Wall`, while `LDFLAGS += -lpthread` supplies the thread library required by `nci_dev.c`.

## Control Flow
The file has no procedural control flow beyond variable assignment and inclusion of `../lib.mk`. The included kselftest make logic performs compilation, installation, and cleanup based on the declared test program.

## Dependencies
It depends on the parent selftest `lib.mk`, a compiler/linker that accepts the flags, and pthreads. The binary itself depends on kernel NFC headers and `/dev/virtual_nci`, but those are represented in `nci_dev.c`, not this file.

## Integration Points
This Makefile integrates `nci_dev` into `tools/testing/selftests/nci` and the broader selftests build system.

## Risks
The linker flag split between `CFLAGS` and `LDFLAGS` is small but important; dropping pthread linkage will fail the test build.

## Test/Build Signals
A successful `make -C tools/testing/selftests/nci` should produce `nci_dev`. Runtime pass/fail is reported by the kselftest harness inside the binary.
