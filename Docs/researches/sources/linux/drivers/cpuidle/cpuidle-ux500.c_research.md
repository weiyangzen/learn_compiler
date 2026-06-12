# Research: sources/linux/drivers/cpuidle/cpuidle-ux500.c

## Purpose
Implements a simple two-state cpuidle driver for the Ux500/DB8500 platform, combining plain WFI with a PRCMU-managed retention state.

## Important APIs/Data Structures
- `master` and `master_lock`: coordinate which CPU is allowed to prepare cluster retention.
- `ux500_enter_idle()`: retention entry routine.
- `ux500_idle_driver`: static two-state `cpuidle_driver` using `ARM_CPUIDLE_WFI_STATE` plus a timer-stopping retention state.

## Control Flow
Probe enables wakeup sources through PRCMU and registers the driver with the cpuidle core. At runtime, each CPU entering the deeper state increments `master`; the last online CPU tries to become master, decouples the GIC, checks peer WFI state and pending interrupts, copies GIC settings into PRCMU, requests `PRCMU_AP_IDLE`, and then both CPUs execute `cpu_do_idle()`. Cleanup decrements `master` and recouples the GIC on error paths.

## Dependencies
Depends on Ux500 PRCMU services, ARM cpuidle helpers, SMP/atomic/spinlock primitives, and the cpuidle core.

## Integration Points
Integrates only through `cpuidle_register()` and PRCMU platform services. There is no DT parsing or governor-specific customization in this file.

## Risks
The retention path is concurrency-sensitive and assumes tight coordination between two CPUs. Error handling is mostly local and returns the requested index even when the platform fell back to WFI after partial setup. Any PRCMU or interrupt-state race can break deep-idle safety.

## Test/Build Signals
Built as a builtin platform driver. Useful runtime signals are successful probe registration and wakeup configuration; deep-idle validation requires exercising dual-CPU retention and interrupt wake paths.
