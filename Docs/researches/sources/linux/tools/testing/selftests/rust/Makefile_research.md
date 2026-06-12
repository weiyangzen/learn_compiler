# Research: sources/linux/tools/testing/selftests/rust/Makefile

## Purpose
Registers the Rust sample module probe script as the selftest program for the rust collection.

## Important APIs/Data Structures
Defines `TEST_PROGS += test_probe_samples.sh` and includes `../lib.mk`.

## Control Flow
No custom build flow exists; the kselftest framework installs/runs the shell script.

## Dependencies
Depends on the generic kselftest make rules.

## Integration Points
Connects Rust module sample probing to installed selftest execution.

## Risks
Since it only lists a script, missing module build coverage is deferred to runtime.

## Test/Build Signals
Build/install success means the script is staged as a test program; runtime pass depends on module availability and modprobe behavior.
