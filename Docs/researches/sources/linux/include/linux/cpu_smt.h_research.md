# Research: sources/linux/include/linux/cpu_smt.h

## Purpose
This header exposes controls for simultaneous multithreading state in the CPU hotplug layer. It lets architectures and core code report, enable, disable, or force-disable SMT.

## Important APIs/data structures
`enum cpuhp_smt_control` describes SMT enabled, disabled, force-disabled, unsupported, and not-implemented states. Enabled builds export `cpu_smt_control`, `cpu_smt_num_threads`, `cpu_smt_disable()`, `cpu_smt_set_num_threads()`, `cpu_smt_possible()`, `cpuhp_smt_enable()`, and `cpuhp_smt_disable()`.

## Control flow
Hotplug/SMT code updates the global control state and number of threads, then enable/disable functions coordinate CPU sibling availability. Without SMP hotplug SMT support, all APIs collapse to one-thread, no-op, or false stubs.

## Dependencies
The header is controlled by `CONFIG_SMP` and `CONFIG_HOTPLUG_SMT`; it has no heavy includes of its own.

## Integration points
It integrates CPU hotplug, topology, security mitigation policy, boot parameters, and sysfs SMT controls.

## Risks
The global `cpu_smt_control` state is security-sensitive because force-disabled SMT may be required for mitigations. Callers must handle `CPU_SMT_NOT_IMPLEMENTED` and must not assume more than one thread in stubbed builds.

## Test/build signals
Coverage requires SMP plus hotplug SMT builds and non-SMP/stub builds. Runtime signals include SMT sysfs state transitions, sibling CPU online/offline behavior, and interaction with mitigation options.
