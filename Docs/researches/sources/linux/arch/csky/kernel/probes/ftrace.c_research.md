# Research: sources/linux/arch/csky/kernel/probes/ftrace.c

## Purpose
This implementation file provides the ftrace.c architecture-specific runtime logic for sources/linux/arch/csky/kernel/probes. The visible entry points center on `kprobe_ftrace_handler`, `NOKPROBE_SYMBOL`, and `arch_prepare_kprobe_ftrace` and the file uses local macros such as architecture encodings to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `kprobe_ftrace_handler`, `NOKPROBE_SYMBOL`, and `arch_prepare_kprobe_ftrace`. Important types or declarations: `struct ftrace_ops`, `struct ftrace_regs`, `struct kprobe`, `struct kprobe_ctlblk`, and `struct pt_regs`. Direct dependencies exposed in the file include `linux/kprobes.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `kprobe_ftrace_handler`, `NOKPROBE_SYMBOL`, and `arch_prepare_kprobe_ftrace` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/kprobes.h`.

## Integration Points
`sources/linux/arch/csky/kernel/probes/ftrace.c` integrates upward with generic kernel subsystems through exported routines such as `kprobe_ftrace_handler`, `NOKPROBE_SYMBOL`, and `arch_prepare_kprobe_ftrace` and downward with architecture support from `linux/kprobes.h`. It is typically selected when the `sources/linux/arch/csky/kernel/probes` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled. Runtime confidence comes from subsystem-specific kernel selftests, boot smoke tests, and architecture exercisers for the touched area.
