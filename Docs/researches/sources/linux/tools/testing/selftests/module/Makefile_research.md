# Research: sources/linux/tools/testing/selftests/module/Makefile

## Purpose
This Makefile registers the module selftest shell program and intentionally avoids building binaries in the module selftest directory.

## Important APIs/Data Structures
- `TEST_PROGS := find_symbol.sh` tells kselftest to install/run the shell test.
- The `all:` target is empty so an argument-less make does not accidentally trigger test execution.
- Includes `../lib.mk` for standard kselftest rules.

## Control Flow
- `make` sees no build products for `all`.
- Kselftest infrastructure picks up `find_symbol.sh` as a test program.
- `clean:` is empty because no generated files are produced here.

## Dependencies
- Depends on the selftests common `lib.mk`.
- Runtime dependencies are in `find_symbol.sh` rather than this Makefile.

## Integration Points
- Connects the module/kallsyms shell stress test to the broader selftests build and run framework.

## Risks
- Since no binaries are built, missing external test modules are only detected at runtime by the shell script or modprobe.
- The empty `all` target is deliberate; changing it could alter kselftest behavior.

## Test/Build Signals
- Build should be effectively a no-op.
- Test discovery should show `find_symbol.sh` as the only program from this directory.
