# Research: sources/linux/include/linux/perf_event.h

## Purpose
Defines the kernel-internal perf event object model, PMU callback interface, sampling data structures, event state machine, software-event hooks, output-buffer helpers, guest callbacks, callchain helpers, security gates, sysfs PMU attribute macros, and disabled stubs.

## Important APIs/Data Structures
Core structures include `perf_callchain_entry`, `perf_raw_frag`, `perf_raw_record`, `perf_branch_stack`, `hw_perf_event`, `pmu`, `perf_addr_filter`, `perf_addr_filters_head`, `perf_event`, `perf_event_context`, `perf_event_pmu_context`, `perf_cpu_context`, `perf_cpu_pmu_context`, `perf_output_handle`, and `perf_sample_data`. Important enums/flags cover PMU capabilities, PMU scope, event states, attach flags, event capabilities, branch sampling helpers, and security levels. Exported APIs cover event allocation/access, reading, enabling/disabling, output, overflow, mmap/exec/comm/fork/text-poke notifications, software events, guest callbacks, callchains, CPU hotplug, and userpage updates.

## Control Flow
Perf events move through OFF/INACTIVE/ACTIVE/ERROR and terminal states while contexts schedule groups onto PMUs. PMU callbacks implement event init, add/del, start/stop, read, transactions, AUX setup, filters, and period validation. Sampling prepares `perf_sample_data`, emits records through `perf_output_handle`, handles overflow, and may trigger wakeups or throttling. Software events use static keys to avoid overhead when disabled. Guest perf callbacks use static calls when configured.

## Dependencies
The header pulls in UAPI perf definitions, optional architecture perf/local64/breakpoint headers, lists, locks, RCU, hrtimers, fs, namespaces, workqueues, ftrace, CPU hotplug, irq work, static keys/calls, cgroups, security, refcounts, and perf register helpers.

## Integration Points
This is the central integration surface for architecture PMU drivers, tracepoints, BPF events, breakpoints, cgroups, scheduler hooks, mmap/exec lifecycle events, AUX tracers, branch sampling, callchains, sysfs PMU discovery, and security policy.

## Risks
The header encodes complex locking: event sibling iteration requires context lock rules; PMU callbacks run with IRQs disabled and sometimes NMI context; address filters have shared parent/child lists. Sampling-size helpers must track UAPI sample flags precisely. Disabled `CONFIG_PERF_EVENTS` stubs return no-ops or errors, so callers must tolerate missing perf support.

## Test/Build Signals
Builds with `CONFIG_PERF_EVENTS`, `CONFIG_HAVE_HW_BREAKPOINT`, `CONFIG_GUEST_PERF_EVENTS`, cgroup perf, tracing, and disabled perf should all compile. Runtime signals include perf tool hardware/software events, sampling, callchains, branch stacks, AUX output, BPF/ksymbol events, cgroup switches, security permission checks, CPU hotplug, and guest callback registration.
