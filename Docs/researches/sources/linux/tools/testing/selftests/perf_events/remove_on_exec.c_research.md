# Research: sources/linux/tools/testing/selftests/perf_events/remove_on_exec.c

## Purpose
Tests `perf_event_attr.remove_on_exec` with inherited SIGTRAP events, ensuring execed children lose inherited events while fork-only children and the parent retain theirs.

## Important APIs/Data Structures
Uses `make_event_attr()`, `sigtrap_handler()`, fixture `remove_on_exec`, global `signal_count`, `PERF_COUNT_HW_INSTRUCTIONS`, `remove_on_exec`, `sigtrap`, and child mode `exec_child`.

## Control Flow
Fixture setup installs a SIGTRAP handler and opens a disabled inherited perf event. Tests cover fork-only propagation, fork+exec with event enabled after exec, event enabled before fork+exec, and a multi-child exec stress case. The same binary re-enters as `exec_child`, installs a handler, signals readiness, and spins until killed or erroneously trapped.

## Dependencies
Depends on `perf_event_open`, hardware instruction events, SIGTRAP `TRAP_PERF` siginfo, fork/exec, pipes, waitpid, and kselftest harness support.

## Integration Points
Exercises perf event inheritance semantics across exec boundaries and uses the test binary itself as the exec target.

## Risks
The tests spin waiting for signals and rely on perf permissions and hardware event availability. Timing sleeps are used to detect erroneous child exits, so very slow systems may affect reliability.

## Test/Build Signals
Passes show fork-only children receive events, execed children remain running until killed, and parent/non-exec child events still trigger. Setup failure to open perf event fails the fixture.
