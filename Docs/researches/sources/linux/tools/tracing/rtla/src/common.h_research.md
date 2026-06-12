# Research: sources/linux/tools/tracing/rtla/src/common.h

## Purpose
This header defines RTLA's shared runtime data structures and function contracts. It is the main interface between mode-specific tools, common runner logic, trace helpers, actions, and timerlat user workload support.

## Important APIs/Data Structures
Core structures are `osnoise_context`, `hist_params`, `common_params`, `osnoise_tool`, and `tool_ops`. Important fields include CPU masks, trace event lists, buffer sizes, warmup/duration/stop thresholds, scheduling/cgroup settings, histogram controls, workload flags, threshold/end actions, and optional `record`/`aa` trace instances.

## Control Flow
The `tool_ops` callbacks define the generic RTLA tool lifecycle: parse args, initialize tool, apply config, enable tracing, run main loop, print stats, optionally analyze, and free mode data. Inline `should_continue_tracing()` tests the action state used by common threshold handling.

## Dependencies
It includes getopt, `actions.h`, `timerlat_u.h`, `trace.h`, and `utils.h`. It assumes CPU set support, libtracefs/libtraceevent types, and RTLA helper definitions from sibling headers.

## Integration Points
`osnoise.c`, `osnoise_top.c`, `osnoise_hist.c`, timerlat mode files, and `common.c` share these structures. The `for_each_monitored_cpu` macro relies on global `nr_cpus` and `common_params.monitored_cpus`.

## Risks
Because `common_params` is embedded inside tool-specific params, `container_of` macros require layout discipline. Many fields use integer flags rather than typed booleans. The macro iteration over monitored CPUs defaults to all CPUs when `common->cpus` is null, so uninitialized masks must be paired with correct `cpus` state.

## Test/Build Signals
Compilation of all RTLA modes validates callback signatures and structure embedding. Runtime signals include correct behavior of common CPU filtering, hist parameter propagation, action propagation, and context restoration.
