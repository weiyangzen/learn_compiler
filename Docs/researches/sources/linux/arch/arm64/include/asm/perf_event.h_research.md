# Research: sources/linux/arch/arm64/include/asm/perf_event.h

## Purpose
Provides the small arm64 perf-architecture glue for BPF register access and for capturing a synthetic caller register frame in profiling contexts.

## Important APIs/Data Structures
Important interfaces are `perf_arch_bpf_user_pt_regs(regs)` when perf events are enabled and `perf_arch_fetch_caller_regs(regs, __ip)`.

## Control Flow
The fetch macro populates a `pt_regs`-style frame with the supplied instruction pointer, current frame pointer, current stack pointer, and an EL1h PSTATE so perf code has a minimally valid register snapshot for callchain or sample reporting.

## Dependencies
Depends on stack-pointer and ptrace register definitions, and optionally on `CONFIG_PERF_EVENTS` for the BPF helper.

## Integration Points
Used by the perf core and BPF/perf integration on arm64 to interpret samples and expose user register state.

## Risks
Although small, this affects observability correctness. Bad synthetic register capture can skew callchains, BPF helper behavior, or unwinding in perf samples.

## Test/Build Signals
Signals are sensible perf callchains and working perf+BPF register access on arm64.
