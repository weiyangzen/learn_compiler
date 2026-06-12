# Research: sources/linux/tools/testing/selftests/sysctl/Makefile

## Purpose
This Makefile registers the sysctl shell selftest with kselftest. It intentionally has no binary build target and only installs/runs `sysctl.sh`.

## Important APIs/Data Structures
`TEST_PROGS := sysctl.sh` declares the script as the test program. The `all:` target is empty so a plain `make` does not accidentally run tests. `include ../lib.mk` supplies kselftest behavior, and `clean:` is empty because there are no generated objects.

## Control Flow
Make parses the empty `all` and `clean` targets and delegates test execution/install rules to `lib.mk`.

## Dependencies
The Makefile depends on kselftest `lib.mk`. Runtime dependencies are in `sysctl.sh`, not here.

## Integration Points
The broader selftests build discovers this directory and treats `sysctl.sh` as the executable test. The comment notes the test expects `kernel.sysctl_writes_strict=1`.

## Risks
Because no build artifact is produced, runtime failures are entirely script/environment dependent. The strict-write expectation may be force-set by the script, affecting host sysctl state during the test.

## Test/Build Signals
Successful build is effectively successful registration of `sysctl.sh`. Runtime pass/fail/skip status comes from the shell script and kselftest conventions.
