# Research: sources/linux/tools/testing/selftests/perf_events/sigtrap_threads.c

## Purpose
Validates synchronous perf SIGTRAP delivery for inherited hardware breakpoint events across threads, including enable, attribute modification, stress, and enable/disable races.

## Important APIs/Data Structures
Defines `NUM_THREADS`, shared `ctx`, `TEST_SIG_DATA()`, `make_event_attr()`, `sigtrap_handler()`, `test_thread()`, and fixture `sigtrap_threads`. Uses `PERF_TYPE_BREAKPOINT`, `HW_BREAKPOINT_RW`, `inherit_thread`, `remove_on_exec`, `sigtrap`, and `sig_data`.

## Control Flow
Fixture setup installs a SIGTRAP handler, opens a disabled breakpoint event on `ctx.iterate_on`, and spawns threads blocked on a barrier. Tests run threads with the event disabled, enabled, modified-and-enabled, high-iteration stress, and a stress loop toggling enable/disable while threads run.

## Dependencies
Depends on hardware breakpoint support, perf SIGTRAP fields in kernel siginfo, pthreads, barriers, atomics, `perf_event_open`, and perf ioctls.

## Integration Points
Exercises perf thread inheritance and synchronous signal metadata used by debuggers and monitoring tools.

## Risks
The stress tests are timing-sensitive and can be affected by hardware breakpoint limits or perf permission settings. The signal handler updates shared state with atomics but still assumes expected signal counts.

## Test/Build Signals
Passes confirm expected signal counts, zero outstanding TID sum, correct `si_addr`, `si_perf_type`, and `si_perf_data`. Event-open failures fail fixture setup.
