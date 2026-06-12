# Research: sources/linux/arch/arm64/kernel/stacktrace.c

## Purpose
- Implements arm64 kernel and user stack unwinding.
- Supports normal traces, reliability-checked traces, BPF stack walks, and compat user unwinding.

## Important APIs/Data Structures
- `struct kunwind_state` extends generic unwind state with task, source type, fgraph/kretprobe flags, and optional `pt_regs`.
- `kunwind_init_*`, `kunwind_next`, and `do_kunwind` drive frame-record traversal.
- `arch_stack_walk`, `arch_stack_walk_reliable`, `arch_bpf_stack_walk`, `dump_backtrace`, and `arch_stack_walk_user` are the main exported behaviors.
- User unwinding uses `struct frame_tail` and `struct compat_frame_tail`.

## Control Flow
- A walk starts from current caller, saved task context, or explicit `pt_regs`.
- `kunwind_next_frame_record` validates frame alignment and stack ownership, detects metadata records, and advances through frame chains.
- `kunwind_recover_return_address` repairs synthetic PCs produced by function-graph tracing and kretprobes.
- Kernel walkers call a consumer callback per frame; reliable walks abort on exception-boundary frames because the next LR is not provably valid.
- User-mode walking copies frame tails from user memory with faults disabled and stops on malformed or non-monotonic frame pointers.

## Dependencies
- Depends on generic unwind helpers, task stack helpers, PAC stripping helpers, ftrace graph tracing, kretprobes, and optional EFI/SDEI stack models.
- Uses `stack_info` descriptions for task, IRQ, overflow, SDEI, and EFI stacks.

## Integration Points
- `profile_pc` in `time.c` relies on `arch_stack_walk`.
- Debugging and crash reporting paths use `dump_backtrace` and `show_stack`.
- BPF and tracing subsystems consume `arch_bpf_stack_walk` and reliable unwind support.

## Risks
- Reliability depends on frame-record discipline; hand-written assembly or nonstandard prologues can reduce trace quality.
- Exception boundaries intentionally truncate reliable walks, which is correct but may surprise callers expecting full traces.
- User unwinding must be defensive against hostile memory; malformed frame chains are expected and terminate the walk.

## Test/Build Signals
- `noinline` and `noinstr` annotations on public walkers show sensitivity to compiler instrumentation.
- Feature-specific branches for `CONFIG_FUNCTION_GRAPH_TRACER`, `CONFIG_KRETPROBES`, `CONFIG_COMPAT`, `CONFIG_EFI`, and SDEI make configuration coverage important.
- The file contains both kernel and user unwind paths, so regressions often surface in perf/BPF/debugging rather than core scheduling.
