# Research: sources/linux/kernel/time/test_udelay.c

## Purpose
This file implements a debugfs-based kernel module for measuring whether `udelay()` waits at least as long as requested. Users configure a microsecond delay and iteration count through `/sys/kernel/debug/udelay_test`, then read the same file to run measurements and report min/average/max latency plus failures.

## Important APIs/data structures
State is protected by `udelay_test_lock` and stored in `udelay_test_usecs` plus `udelay_test_iterations`. Important functions are `udelay_test_single()`, `udelay_test_show()`, `udelay_test_open()`, `udelay_test_write()`, `udelay_test_init()`, and `udelay_test_exit()`. File operations use `single_open`, `seq_read`, `seq_lseek`, and `single_release`.

## Control flow
Writing parses `USECS [ITERS]` from a small user buffer, defaulting iterations when omitted, then stores the configuration under the mutex. Reading snapshots the configuration. If both values are positive, it runs `udelay_test_single()`, which samples `ktime_get_ns()` around each `udelay(usecs)`, tracks min/max/sum, allows up to 0.5 percent fast behavior, counts failures, and prints one result line. If `usecs` is zero, the read prints usage plus `loops_per_jiffy` and current ktime.

## Dependencies
The module depends on debugfs, delay calibration (`udelay()` and `loops_per_jiffy`), ktime reads, seq_file helpers, module init/exit, mutexes, and user-copy helpers. It is not part of the production tick or POSIX timer path, but it validates a primitive used by low-level timing-sensitive code.

## Integration points
It creates a single debugfs file named `udelay_test` at module init and removes it at exit. The observable interface is manual: write configuration, then read results. It can help validate platform delay calibration that may affect code choosing between busy waits and sleep helpers in `sleep_timeout.c`.

## Risks
The test itself is sensitive to scheduling, interrupts, CPU frequency behavior, and ktime read overhead, so failures may reflect system noise or calibration issues. It only checks for being too fast using a fixed 0.5 percent allowance; it does not fail slow delays. Large iteration counts can make the read path monopolize CPU time because `udelay()` busy-waits.

## Test/build signals
Build signal is module compilation with debugfs available. Runtime signal is creation of `/sys/kernel/debug/udelay_test`, correct parsing of writes, stable output formatting, and reasonable failure counts for configured delays across CPU frequency and load conditions.
