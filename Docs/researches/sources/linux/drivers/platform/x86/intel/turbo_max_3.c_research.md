# Research: sources/linux/drivers/platform/x86/intel/turbo_max_3.c

## Purpose
Implements legacy Intel Turbo Boost Max Technology 3.0 priority discovery and scheduler ITMT enablement for older platforms using the overclocking mailbox MSR.

## Important APIs/Data Structures
Defines mailbox constants for `MSR_OC_MAILBOX`, command offsets, busy bit, and favored-core control command. `get_oc_core_priority()` reads a core priority for a CPU. A work item enables scheduler ITMT after priorities are populated.

## Control Flow
Module init matches supported CPU models and installs a CPU hotplug online callback. For each online CPU, the callback reads the core priority via mailbox MSR, stores it in scheduler priority state, and schedules work. The work function enables `sysctl_sched_itmt_enabled`.

## Dependencies
Uses x86 CPU matching, MSR access, CPU hotplug callbacks, scheduler ITMT interfaces, workqueues, and delay/retry polling.

## Integration Points
Provides legacy platform support before architectural CPPC-style favored-core interfaces. It feeds scheduler topology priority so favored cores can receive preferred scheduling.

## Risks
Mailbox busy handling is retry-based and can fail per CPU. Incorrect priorities affect scheduling decisions. The driver sets global ITMT policy once any supported CPU path schedules the work.

## Test/Build Signals
Runtime signals include successful CPU hotplug registration, nonzero core priorities, and ITMT enablement. Build requires scheduler ITMT and x86 MSR support.
