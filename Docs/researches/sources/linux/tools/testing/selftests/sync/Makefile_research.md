# Research: sources/linux/tools/testing/selftests/sync/Makefile

## Purpose
This Makefile builds the sync fence selftest executable from a shared harness, sync helpers, and multiple test object files.

## Important APIs/data structures
- Adds `-O2 -g -std=gnu89 -pthread -Wall -Wextra` and `$(KHDR_INCLUDES)` to `CFLAGS`.
- Adds `-pthread` to `LDFLAGS`.
- Declares `TEST_CUSTOM_PROGS := $(OUTPUT)/sync_test`.
- Builds shared objects `sync_test.o` and `sync.o`, plus test objects for alloc, fence, merge, wait, and stress cases.

## Control flow
The `all` target builds `sync_test`. Pattern rules compile shared objects with full CFLAGS and test objects with default object compilation flags, then the link rule combines all objects into the custom test binary.

## Dependencies
It depends on pthread support, kernel headers, the local sync selftest C sources, and common kselftest make rules.

## Integration points
`lib.mk` treats `TEST_CUSTOM_PROGS` as a custom runnable/installable test. The resulting `sync_test` binary aggregates all listed sync fence test modules.

## Risks
Object lists must remain synchronized with available test sources. Different compile flags for shared objects and test objects may hide or expose warnings differently.

## Test/build signals
Successful build emits `$(OUTPUT)/sync_test` and all intermediate objects. Runtime signal is the aggregated sync selftest pass/fail output from that binary.
