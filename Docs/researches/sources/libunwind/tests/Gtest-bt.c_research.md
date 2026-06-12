# Research: sources/libunwind/tests/Gtest-bt.c

## Purpose
Exercises ordinary backtracing and backtracing through signal handlers using the generic libunwind API.

## Important APIs/Data Structures
`unw_getcontext()`, `unw_init_local()`, `unw_step()`, `unw_get_reg()`, `unw_get_proc_name()`, `unw_get_proc_info()`, `sigaction()`, `backtrace()`.

## Control Flow
Calls a deep helper chain, prints or inspects each frame through explicit `unw_step()` traversal, then triggers `SIGTERM` and repeats the walk from a signal handler, including optional alternate-signal-stack coverage in the latter half of the file.

## Dependencies
Depends on libunwind plus system signal and `execinfo` interfaces.

## Integration Points
Named `Gtest-bt` in `check_PROGRAMS_cdep`; `tests/Makefile.am` links it against `$(LIBUNWIND)` and `$(LIBUNWIND_local)`. `Ltest-bt.c` is the local-only variant.

## Risks
The test inspects symbol names and frame sequencing in verbose mode, so optimizer or platform differences can affect diagnostics. Signal-path expectations are also ABI-sensitive.

## Test/Build Signals
Direct check target in `tests/Makefile.am`.
