# Research: sources/linux/tools/testing/selftests/tc-testing/Makefile

## Purpose
This Makefile registers the tc-testing suite with kselftest. It installs the driver script plus Python framework files, plugins, test catalogs, helper scripts, and eBPF action assets needed by `tdc`.

## Important APIs/Data Structures
`TEST_PROGS += tdc.sh` declares the executable wrapper. `TEST_FILES := action-ebpf tdc*.py Tdc*.py plugins plugin-lib tc-tests scripts` lists supporting files to copy/install with the test. `include ../lib.mk` delegates standard selftest rules.

## Control Flow
Make only declares test assets and includes kselftest rules; there is no local build logic beyond file registration.

## Dependencies
The Makefile depends on the kselftest `lib.mk` and assumes the listed tc-testing files exist. Runtime dependencies include Python, iproute2 `tc`, optional plugins, kernel networking features, and root privileges.

## Integration Points
The broader selftests install/run flow uses this Makefile to package `tdc.sh` and the tc-testing tree. JSON files under `tc-tests` are consumed by the Python runner.

## Risks
Any new required runtime asset must be added to `TEST_FILES` or installed tests may fail even if they pass in-tree. No compile-time validation is performed for JSON schemas or plugin imports.

## Test/Build Signals
Build/install success means kselftest recognized `tdc.sh` and copied the supporting tree. Actual pass/fail comes from the tdc harness and test catalogs.
