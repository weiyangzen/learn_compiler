# Research: sources/linux/tools/testing/selftests/coredump/Makefile

## Purpose
Builds the coredump selftest programs and installs the stackdump helper script used by pipe-style core_pattern tests.

## Important APIs/Data Structures
Declares TEST_GEN_PROGS for stackdump_test, coredump_socket_test, and coredump_socket_protocol_test; TEST_FILES includes stackdump; CFLAGS add warnings, no optimization, debug info, and kernel/tool header include paths.

## Control Flow
The makefile delegates common build/install/run behavior to ../lib.mk and adds explicit prerequisites so each generated coredump test is linked with coredump_test_helpers.c.

## Dependencies
Depends on the kselftest make framework, local coredump C sources, stackdump script, kernel UAPI headers, and tool include headers.

## Integration Points
Exports these tests to the tools/testing/selftests coredump suite and ensures the shared helper implementation is rebuilt into each binary.

## Risks
Missing helper dependencies would produce unresolved references or stale binaries; using -O0 is intentional for debug-friendly tests but can hide optimization-sensitive build issues.

## Test/Build Signals
Successful make in the coredump directory should produce the three test binaries and stage stackdump as a test file.
