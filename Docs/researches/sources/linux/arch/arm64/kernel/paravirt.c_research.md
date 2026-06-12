# Research: sources/linux/arch/arm64/kernel/paravirt.c

## Purpose
Implements arm64 paravirtual stolen-time support backed by SMCCC hypervisor calls.

## Important APIs/Data Structures
Important functions are `pv_time_init()`, `para_steal_clock()`, `stolen_time_cpu_online()`, `stolen_time_cpu_down_prepare()`, and the early param parser `parse_no_stealacc()`. Per-CPU state is stored in `struct pv_time_stolen_time_region`.

## Control Flow
Initialization probes the hypervisor for PV-time support using `ARM_SMCCC_ARCH_FEATURES_FUNC_ID` and `ARM_SMCCC_HV_PV_TIME_FEATURES`. If supported, CPU hotplug callbacks map or unmap each CPU’s stolen-time shared structure. Runtime accounting then reads the shared memory via RCU in `para_steal_clock()`; `pv_time_init()` wires that function into the generic static call and optionally enables runqueue-level steal accounting unless `no-steal-acc` was supplied.

## Dependencies
Depends on SMCCC invocation helpers, CPU hotplug state management, RCU, memremap/memunmap, static calls, and scheduler cputime hooks.

## Integration Points
This is the arm64 architecture implementation behind generic paravirtual steal-time accounting. The scheduler consumes the static call once enabled.

## Risks
The shared stolen-time structure exists per CPU and is hotplug managed, so the code must tolerate callers racing with bringup or teardown. It also trusts the hypervisor ABI revision/attribute values and warns if they do not match the expected format.

## Test/Build Signals
Runtime signals include `using stolen time PV` on success and warnings for failed mappings or unexpected revision/attributes. The early param `no-steal-acc` disables one of the static keys without disabling the base PV clock.
