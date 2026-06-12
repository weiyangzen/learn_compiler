# Research: sources/linux/tools/testing/selftests/livepatch/test_modules/test_klp_callbacks_busy.c

## Purpose
Target module with a workqueue function that can block livepatch transition consistency checks.

## Important APIs/Data Structures
Uses module parameter `block_transition`, `DECLARE_WORK`, `DECLARE_COMPLETION`, `busymod_work_func`, `flush_work`, and `READ_ONCE`/`WRITE_ONCE`.

## Control Flow
Init schedules work and waits until the work function starts. If not blocking, init flushes the work so logs are deterministic. If blocking, work loops until exit clears the parameter. Exit clears the flag, flushes work, and logs exit.

## Dependencies
Depends on kernel workqueues, completions, sleep, and module infrastructure.

## Integration Points
Targeted by `test_klp_callbacks_demo.c` and driven by `test-callbacks.sh` busy-transition scenarios.

## Risks
If cleanup does not clear `block_transition`, unload could hang. The test relies on the function remaining active to stall livepatch safely.

## Test/Build Signals
Expected dmesg includes init, work enter, optional delayed work exit, and module exit messages.
