# Research: sources/linux/include/linux/nmi.h

## Purpose
Declares lockup detector, watchdog, NMI touch, hardlockup, softlockup, hung-task reset, and CPU backtrace interfaces.

## Important APIs/Data Structures
APIs include lockup detector init/retry/poweroff, softlockup watchdog touch functions, hardlockup detector control, perf hardlockup controls, watchdog start/stop/probe/enable/disable/reconfigure, buddy checks, CPU backtrace triggers, NMI backtrace callbacks, hardware sample period, perf availability, hrtimer threshold update, and stall snapshot/check helpers. Global state includes watchdog enable bits, thresholds, panic flags, cpumasks, sysctl flags, and hardlockup masks.

## Control Flow
Watchdog and detector code periodically touches or checks per-CPU state. Long-running code can call touch helpers to avoid false positives. Backtrace trigger helpers request NMI-based stack dumps for selected CPUs when configured, otherwise return false/no-op.

## Dependencies
Depends on scheduler, architecture IRQ/NMI headers, cpumasks, perf/hardlockup configuration, and optional SMP/lockup detector configs.

## Integration Points
Used by scheduler/watchdog subsystems, panic/debug paths, sysctl handlers, perf-based hardlockup detection, and architecture NMI implementations.

## Risks
Many functions compile to stubs depending on config, so callers must not assume runtime support. Watchdog operations often run in NMI/IRQ-sensitive contexts. A visible typo-like macro name `WATCHDOG_SOFTOCKUP_ENABLED` is part of this header and should not be casually renamed without checking users.

## Test/Build Signals
Build combinations for softlockup, hardlockup, perf detector, SMP, and backtrace support. Tests should cover watchdog touch/reconfigure, CPU hotplug callbacks, forced lockup detection, all-CPU backtraces, and disabled-config stubs.
