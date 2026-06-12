# Research: sources/linux/drivers/idle/intel_idle.c

## Purpose
`intel_idle.c` implements the native x86 cpuidle driver for Intel processors that support MWAIT. It replaces or augments ACPI processor idle handling with CPU-model-specific C-state tables, optional ACPI `_CST` extraction, MWAIT-based idle entry callbacks, CPU hotplug registration, and limited sysfs/module-parameter control over selected idle-state behavior.

## Important APIs/Data Structures
- `struct cpuidle_driver intel_idle_driver` is the cpuidle driver registered with the cpuidle core.
- `struct idle_cpu` binds an Intel CPU model to a static C-state table and policy flags such as auto-demotion disable, C1E promotion behavior, C1 demotion support, and ACPI use.
- Numerous `struct cpuidle_state ..._cstates[]` tables describe per-family idle states, including names, descriptions, latencies, target residencies, MWAIT hints encoded in flags, and optional special flags.
- `intel_idle()`, `intel_idle_irq()`, `intel_idle_ibrs()`, `intel_idle_xstate()`, and `intel_idle_s2idle()` are cpuidle entry callbacks that all ultimately issue MWAIT with different interrupt, IBRS, xstate, or suspend-to-idle handling.
- `intel_idle_ids[]` and `intel_mwait_ids[]` are x86 CPU match tables used by `intel_idle_init()`.
- Module parameters include `max_cstate`, `states_off`, `force_irq_on`, `ibrs_off`, `no_acpi`, `use_acpi`, `no_native`, and `table`.
- Optional sysfs attribute `intel_c1_demotion` appears under the CPU cpuidle group when the matched CPU advertises C1 demotion support.

## Control Flow
Initialization starts at `subsys_initcall_sync(intel_idle_init)`. The driver rejects explicit kernel idle overrides, `max_cstate=0`, unsupported CPU IDs, missing MWAIT support, or CPUID MWAIT capabilities that lack interrupt-break support. It then selects native CPU data from `intel_idle_ids[]`, optionally falls back to ACPI `_CST`, allocates per-CPU `cpuidle_device` storage, initializes the cpuidle state list, applies `intel_idle.table` overrides, installs sysfs, registers the cpuidle driver, and registers a CPU hotplug online callback.

State construction begins with the poll state, then either copies model-specific states through `intel_idle_init_cstates_icpu()` or builds states from ACPI through `intel_idle_init_cstates_acpi()`. Native initialization applies model-specific fixups such as Ivy Town socket table selection, Broxton IRTL latency reads, Skylake-H C8/C9 disabling, server package-C-state latency adjustments, or Bay/Cherry Trail demotion-disable writes. Each candidate state is checked against `max_cstate`, MWAIT substate availability, disabled masks, ACPI default-off policy, timer-stop requirements, and entry-method constraints.

At runtime, cpuidle calls the selected state `.enter` callback, which encodes the state MWAIT hint from `state->flags` and calls `mwait_idle_with_hints()`. CPU online events register any not-yet-registered per-CPU cpuidle device and apply per-CPU MSR policy for demotion and C1E promotion. Error paths unwind cpuidle registration, sysfs, and per-CPU allocation.

## Dependencies
- Linux cpuidle core, CPU hotplug, tick broadcast, sysfs, module parameters, ACPI processor C-state support, and scheduler SMT state.
- x86-specific CPUID, MWAIT, MSR, topology, TSC, FPU, and speculative-control helpers.
- Intel family/model IDs from `asm/intel-family.h`.

## Integration Points
- Registers as the platform cpuidle driver and per-CPU cpuidle devices.
- Uses ACPI `_CST` only when available and permitted by configuration/parameters.
- Interacts with CPU hotplug through `cpuhp_setup_state()`.
- Exposes read-only module parameters and optional CPU sysfs control for C1 demotion.
- Coordinates with tick broadcast when local APIC timers are not reliable in deeper idle states.
- Updates architecture state for dead SMT siblings after successful initialization.

## Risks
- C-state tables and MWAIT hints are highly CPU-model-specific; incorrect flags or latency/residency values can hurt power, latency, or stability.
- MSR writes for demotion, C1E promotion, IRTL-derived latency, or package C-state controls affect platform-wide power policy.
- The command-line table parser mutates a fixed-size buffer and rejects invalid ordering, but bad tuning values can still change power/latency behavior significantly.
- ACPI/native selection is subtle: `no_acpi`, `use_acpi`, and `no_native` interact with CPU model defaults and can disable the driver if no usable state source remains.
- IBRS and IRQ-enabled entry methods are mutually constrained; wrong combinations could violate mitigation assumptions.

## Test/Build Signals
- Built with x86 idle/cpuidle kernel support and optional `CONFIG_ACPI_PROCESSOR_CSTATE`.
- Functional signals include successful `intel_idle_init()` logs, cpuidle state directories under sysfs, CPU hotplug registering devices, and no fallback message yielding to another cpuidle driver.
- Boot parameters `intel_idle.max_cstate`, `intel_idle.states_off`, and `intel_idle.table` are direct test vectors for initialization and validation paths.
- Runtime validation should include suspend-to-idle, CPU hotplug, tick broadcast behavior on non-ARAT systems, and C1 demotion sysfs reads/writes where supported.
