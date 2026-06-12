# Research: sources/linux/arch/powerpc/platforms/pseries/ras.c

## Purpose
This file is the pseries RAS hub for hotplug events, environmental/power warnings, internal hardware errors, and machine-check/FWNMI recovery. It connects RTAS event sources and FWNMI buffers to Linux logging, orderly shutdown, DLPAR work, and machine-check event reporting.

## Important APIs/Data Structures
- IRQ handlers: `ras_hotplug_interrupt()`, `ras_epow_interrupt()`, and `ras_error_interrupt()`.
- FWNMI helpers: `fwnmi_get_errinfo()`, `fwnmi_release_errinfo()`, and `pSeries_system_reset_exception()`.
- Machine-check pipeline: `mce_handle_error()`, `pSeries_machine_check_log_err()`, `pSeries_machine_check_exception()`, and `pseries_machine_check_realmode()`.
- Platform-specific packed structures `pseries_mc_errorlog` and `epow_errorlog`.

## Control Flow
`init_ras_IRQ()` registers internal-error and EPOW interrupt handlers at subsystem init, while `init_ras_hotplug_IRQ()` defers hotplug IRQ registration to late init because handlers may touch other subsystems. Interrupt handlers call `check-exception`, log the returned RTAS buffers, and either queue hotplug work, parse EPOW actions into warnings or shutdown paths, or force immediate power-off on fatal hardware errors. Machine-check handling has a real-mode phase that extracts and copies the FWNMI error log, attempts limited early recovery for SLB/ERAT cases, releases the interlock, and then a virtual-mode phase that maps RTAS details into generic `machine_check_event` records and recovery decisions.

## Dependencies
This file depends on RTAS event infrastructure, OF event-source nodes, DLPAR workqueue/hotplug handlers, the generic machine-check subsystem, reboot/poweroff helpers, and low-level pseries FWNMI registration done by `setup.c`.

## Integration Points
It integrates directly with DLPAR by queueing memory/CPU/pmem hotplug logs, with the generic Linux error-logging path through `log_error()`, with orderly/emergency shutdown code for EPOW and fatal errors, and with the machine descriptor via exported exception handlers declared in `pseries.h`.

## Risks
This code sits on fatal paths where partial recovery and logging race against repeated faults. The per-CPU FWNMI buffer is intentionally lockless, so nested machine checks can corrupt the copied log, but that tradeoff avoids delaying interlock release. Several flows can power off the machine immediately after logging. Correct interpretation of packed RTAS error sections is essential and firmware-version sensitive.

## Test/Build Signals
Build signals are the pseries initcalls plus the machine-descriptor exception hooks consumed from `setup.c`. Runtime signals are strong: `pr_emerg()`/`pr_err()` messages, queued hotplug work, and visible shutdown behavior under EPOW or fatal RTAS error conditions. There are no unit tests; realistic validation requires firmware event injection or hardware/PHYP environments that can produce RTAS and FWNMI events.
