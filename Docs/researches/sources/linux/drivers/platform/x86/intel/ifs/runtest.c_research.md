# Research: sources/linux/drivers/platform/x86/intel/ifs/runtest.c

## Purpose
This file executes IFS tests on target CPU cores. It coordinates SMT siblings, writes activation MSRs, retries interrupted work, records status, and reports failures for SAF, Array BIST, and SBAF.

## Important APIs/Data Structures
`struct run_params` and `struct sbaf_run_params` pass activation/status data into stop-machine callbacks. Status message tables decode SAF and SBAF error codes. Atomic counters coordinate sibling arrival before MSR activation. `do_core_test()` is the exported execution entry point.

## Control Flow
`do_core_test()` locks CPU hotplug, validates the target CPU is online, dispatches by test type, and releases the lock. SAF runs `ifs_test_core()`, which repeatedly uses `stop_core_cpuslocked()` to invoke `doscan()` on all SMT siblings and advances chunk ranges until pass, fail, timeout, or no progress. Array BIST uses either legacy `MSR_ARRAY_BIST` or gen1 trigger/status MSRs. SBAF similarly iterates bundles/programs through `dosbaf()`.

## Dependencies
The file depends on CPU hotplug locking, stop-machine core coordination, SMT masks, NMI watchdog touching, delay/timing helpers, MSR access, and trace events `intel_ifs`.

## Integration Points
`sysfs.c` calls `do_core_test()` from `run_test`. `load.c` must have populated loaded firmware state for SAF and SBAF. Results are written into `ifs_data` for `details` and `status` sysfs reads.

## Risks
Tests intentionally stop execution on target cores for potentially long periods. Retry logic must distinguish transient interruptions from true signature/control failures. Only the first logical CPU on a core reports status, making sibling coordination correctness critical. Timeouts or partial progress are surfaced as software error codes.

## Test/Build Signals
Runtime signals include `run_test` writes returning success, tracepoints for SAF/SBAF status, `status` becoming `pass`, `fail`, or `untested`, and detailed MSR values in `details`. Offline CPUs return `-EINVAL`; unloaded SAF/SBAF returns `-EPERM`.
