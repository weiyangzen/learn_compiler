# Research: sources/icecream/daemon/load.cpp

## Purpose
This file gathers host load and memory statistics for the Icecream daemon to report to the scheduler. It abstracts platform-specific CPU and memory sampling across Linux, BSD-like systems, and Mach-based systems, and it can synthesize load averages when the platform lacks `getloadavg()`.

## Important APIs/Data Structures
The main public function is `fill_stats()`. Internally, `CPULoadInfo` stores both the last raw tick counters and the derived user/nice/system/idle percentages; helpers include `updateCPULoad()`, `calculateMemLoad()`, `compute_load()`, `getEpocTime()`, and `fakeloadavg()`.

## Control Flow
`fill_stats()` updates a static `CPULoadInfo`, exposes idle and nice load to the caller, and optionally fills a `StatsMsg` with memory fill grade, scaled load averages, and free memory. Under the hood, CPU sampling reads from `kern.cp_time`, Mach host statistics, or `/proc/stat` depending on platform macros; memory sampling similarly chooses sysctl/Mach queries or parses `/proc/meminfo`, and if `getloadavg()` is unavailable the file maintains a stateful exponential-decay approximation based on the current job count hint.

## Dependencies
This unit depends on `load.h`, `comm.h`, `logging.h`, and many platform headers selected by configure results, including Mach, sysctl, kinfo, and Linux procfs access. Its behavior is strongly shaped by macros such as `USE_MACH`, `USE_SYSCTL`, and `HAVE_GETLOADAVG`.

## Integration Points
The daemon uses `fill_stats()` when composing `StatsMsg` updates for the scheduler, which makes this file part of host selection and scheduling quality. The `hint` parameter also ties scheduler-visible load approximation to daemon-local job counts on platforms lacking native load averages.

## Risks
Platform divergence is the major risk: each OS path uses different kernel interfaces, and bugs may surface only on rarely tested targets. The fake load average implementation is explicitly stateful and not thread-safe, and it appears to update each load bucket from `loads[0]` rather than its own previous value, which is a subtle correctness point worth scrutiny.

## Test/Build Signals
This file exposes strong runtime signals when procfs files are missing or unreadable, and its compile surface depends on many configure checks from `configure.ac`. Cross-platform build success and scheduler telemetry sanity are the primary ways to validate it.
