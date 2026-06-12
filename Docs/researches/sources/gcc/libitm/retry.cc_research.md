# Research: sources/gcc/libitm/retry.cc

## Purpose
Chooses which TM backend to start with, how to react to restart reasons, and how to adapt the default method to thread-count and environment settings.

## Important APIs/Data Structures
Uses atomic `default_dispatch`, `default_dispatch_user`, `gtm_thread::decide_retry_strategy`, `decide_begin_dispatch`, `set_default_dispatch`, `parse_default_method`, and `number_of_threads_changed`.

## Control Flow
On restart, the file may reinitialize a method group, escalate to serial or serial-irrevocable mode, or keep the current backend. On first entry, it chooses a dispatch based on code properties and current default. Thread-registration callbacks initialize defaults, honor `ITM_DEFAULT_METHOD`, prefer `serialirr` for one thread, and otherwise prefer HTM or `ml_wt`.

## Dependencies
Depends on `libitm_i.h`, serial lock transitions, backend factory functions, environment variables, and code-property flags from `libitm.h`.

## Integration Points
This is the policy layer connecting compiler hints, runtime restart causes, and backend implementations. All transactional begins and restarts eventually flow through here.

## Risks
Policy mistakes can turn correctness issues into progress failures or needless serialization. The file also relies on nuanced synchronization around `default_dispatch` and serial-lock state.

## Test/Build Signals
Method-selecting tests such as `priv-1.c` and general cancel/reentrant tests validate retry escalation paths indirectly. Build-time support for HTM affects the chosen defaults.
