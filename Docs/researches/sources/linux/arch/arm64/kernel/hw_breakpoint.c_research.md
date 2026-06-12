# Research: sources/linux/arch/arm64/kernel/hw_breakpoint.c

## Purpose
Implements the arm64 perf-backed hardware breakpoint and watchpoint backend, including register programming, attribute parsing, exception handling, single-step suspension, and CPU restore logic.

## Important APIs/Data Structures
Primary APIs are `arch_install_hw_breakpoint()`, `arch_uninstall_hw_breakpoint()`, `hw_breakpoint_arch_parse()`, `do_breakpoint()`, `do_watchpoint()`, `try_step_suspended_breakpoints()`, `hw_breakpoint_thread_switch()`, and `hw_breakpoint_pmu_read()`. Data structures include per-CPU slot arrays for breakpoint/watchpoint events, `struct arch_hw_breakpoint`, `struct arch_hw_breakpoint_ctrl`, and per-thread `debug_info` state.

## Control Flow
Userspace/perf requests are converted into arm64-specific control fields by `arch_build_bp_info()` and `hw_breakpoint_arch_parse()`, which validate type, length, privilege, and alignment. Install/uninstall routes through `hw_breakpoint_control()`, which allocates a register slot, computes control/value registers, and enables debug monitors. Exception handlers scan active slots, verify address/byte-select matches, report events to perf, and if using the default overflow handler temporarily disable matching breakpoints/watchpoints and enable single-step. `try_step_suspended_breakpoints()` later reenables them after the single-step trap.

## Dependencies
Relies on perf breakpoint core, arm64 debug monitor helpers, per-CPU slot storage, low-level debug register accessors, CPU hotplug state registration, and CPU suspend restore hooks. Compat-task handling introduces additional rules for Thumb/AArch32 lengths and alignment.

## Integration Points
This file sits between generic perf/hw_breakpoint code and architecture debug hardware. It also interacts with ptrace-compatible breakpoint semantics, task-switch state, user-mode single-step, and suspend/hotplug reprogramming.

## Risks
The biggest risk is mismatching architectural byte-select semantics or reported watchpoint addresses, which the code handles with heuristic nearest-match logic. EL0 vs EL1 privilege handling and temporary disabling during single-step are subtle; mistakes can cause recursive traps or missed events. Compat fixups deliberately emulate deprecated behavior and are a maintenance hotspot.

## Test/Build Signals
Initialization logs how many breakpoint/watchpoint registers were found and registers both CPU hotplug and CPU-suspend restore hooks. Parsing errors and invalid privilege/type combinations surface as `-EINVAL`, while broken slot accounting warns at runtime.
