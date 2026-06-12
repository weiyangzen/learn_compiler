# Research: sources/linux/include/linux/hw_breakpoint.h

## Purpose
This header exposes the kernel hardware breakpoint API built on perf events. It supports ptrace breakpoints, kernel-wide per-CPU breakpoints, slot reservation, breakpoint modification, and architecture-specific breakpoint metadata.

## Important APIs/Data Structures
`enum bp_type_idx` distinguishes instruction and data breakpoint register classes, with mixed-register architectures mapping both to index 0. `hw_breakpoint_init()` initializes a `perf_event_attr` for pinned breakpoint events with sample period 1. `ptrace_breakpoint_init()` adds kernel exclusion for ptrace use. Registration APIs include `register_user_hw_breakpoint()`, `register_wide_hw_breakpoint_cpu()`, and `register_wide_hw_breakpoint()`. Modification and lifecycle APIs include `modify_user_hw_breakpoint()`, `modify_user_hw_breakpoint_check()`, `register_perf_hw_breakpoint()`, `unregister_hw_breakpoint()`, and `unregister_wide_hw_breakpoint()`. Slot APIs include debugger and generic reservation/release helpers.

## Control Flow
Callers initialize `perf_event_attr`, set address/type/length fields, and register the breakpoint against a task or CPU scope. The perf subsystem invokes the provided overflow handler on hits. Modification paths update an existing event, optionally checking validity. Slot reservation functions coordinate scarce hardware resources. Disabled builds return `NULL`, `-ENOSYS`, false, or no-op values.

## Dependencies
The header depends on `linux/perf_event.h`, UAPI hardware breakpoint definitions, `struct arch_hw_breakpoint`, and `CONFIG_HAVE_HW_BREAKPOINT`. Architecture support determines actual register availability and type layout.

## Integration Points
It integrates with ptrace, perf, debug register management, kernel instrumentation, and architecture breakpoint backends. `counter_arch_bp()` exposes the architecture-specific state embedded in `perf_event`.

## Risks
Hardware breakpoint slots are scarce and architecture-specific. Incorrect attr setup can produce unavailable, imprecise, or overly broad breakpoints. Failing to unregister wide breakpoints leaks per-CPU events. Disabled stubs can make users think registration succeeded if they only test for non-error behavior in a weak way.

## Test/Build Signals
Build with and without hardware breakpoint support, and on architectures with mixed and separate instruction/data registers. Runtime signals include ptrace watchpoint tests, perf breakpoint tests, slot exhaustion handling, CPU-hotplug behavior for wide breakpoints, and cleanup after unregister.
