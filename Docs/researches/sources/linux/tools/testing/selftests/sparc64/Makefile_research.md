# Research: sources/linux/tools/testing/selftests/sparc64/Makefile

## Purpose
This Makefile gates sparc64 selftests to sparc64 hosts and delegates subdirectory builds, installs, and cleanup.

## Important APIs/data structures
- Normalizes `ARCH` from `uname -m`, mapping `x86_64` to `x86`.
- For non-sparc64, defines a no-op `nothing` target and silent phony targets.
- For sparc64, sets `SUBDIRS := drivers` and `TEST_PROGS := run.sh`.
- Overrides `INSTALL_RULE` and `CLEAN` to recurse into subdirectories.

## Control flow
If `ARCH` is not `sparc64`, the Makefile intentionally does nothing. On sparc64, it includes `../lib.mk`, builds each subdirectory into a matching `$(OUTPUT)` subdirectory, copies subdir test scripts when present, installs recursively, and cleans recursively.

## Dependencies
It depends on the kselftest make infrastructure, `make`, `rsync`, and the `drivers` subdirectory Makefile. Runtime tests depend on sparc64 hardware and kernel support.

## Integration points
The top-level sparc64 selftest entry point is `run.sh`, which invokes the drivers test script. The recursive rules keep driver outputs under `$(OUTPUT)/drivers`.

## Risks
Non-sparc64 builds produce no test artifacts by design, so cross-build expectations must account for the architecture gate. Recursive install and clean behavior depends on matching subdirectory conventions.

## Test/build signals
On sparc64, successful build creates driver test outputs and `run.sh` is available as the test program. On other architectures, the expected signal is a no-op build.
