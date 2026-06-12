# Research: sources/linux/tools/testing/selftests/sched_ext/hotplug.bpf.c

## Purpose
Implements sched_ext BPF schedulers for CPU hotplug behavior, one with explicit hotplug callbacks and one without.

## Important APIs/Data Structures
Defines `UEI_DEFINE(uei)`, `hotplug_exit`, helper `exit_from_hotplug()`, sleepable callbacks `hotplug_cpu_online` and `hotplug_cpu_offline`, and two struct_ops objects `hotplug_cb_ops` and `hotplug_nocb_ops`.

## Control Flow
The callback-enabled scheduler exits from CPU online/offline callbacks with a restart-coded reason. The no-callback scheduler relies on kernel hotplug handling. Exit records UEI for both variants.

## Dependencies
Depends on sched_ext hotplug callbacks, `scx_bpf_exit()`, `scx_bpf_create_dsq()`, and constants from `hotplug_test.h`.

## Integration Points
Paired with `hotplug.c`, which toggles CPU online state and validates callback-defined versus kernel-defined exit reason codes.

## Risks
CPU hotplug requires privileges and an online/offline-capable CPU. Race timing around hotplug sequence observation can affect attach behavior.

## Test/Build Signals
Pass requires UEI kind/code matching expected BPF or kernel restart reason.
