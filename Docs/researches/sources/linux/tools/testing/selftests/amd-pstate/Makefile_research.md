# Research: sources/linux/tools/testing/selftests/amd-pstate/Makefile

## Purpose
Registers amd-pstate shell selftests and companion files with kselftest.

## Important APIs/Data Structures
Defines a no-op `all`, includes tracer scripts as `TEST_FILES`, sets `TEST_PROGS += run.sh`, and includes `basic.sh`, `tbench.sh`, and `gitsource.sh` as test files.

## Control Flow
kselftest `lib.mk` handles install/run metadata for the shell program and files.

## Dependencies
Depends on the kselftest shell harness and relative tracer script paths under `tools/power/x86`.

## Integration Points
Integrated as `amd-pstate` from the top-level selftests Makefile.

## Risks
The Makefile does not build binaries; runtime prerequisites are enforced in shell scripts. Relative tracer paths must remain valid after install.

## Test/Build Signals
`make -C .../amd-pstate` should stage `run.sh` and listed files; actual testing happens by executing `run.sh`.
