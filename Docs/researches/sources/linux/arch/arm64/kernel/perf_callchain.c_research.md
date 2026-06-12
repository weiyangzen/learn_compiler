# Research: sources/linux/arch/arm64/kernel/perf_callchain.c

## Purpose
Implements perf callchain collection for arm64 user and kernel stacks.

## Important APIs/Data Structures
Exports `perf_callchain_user()` and `perf_callchain_kernel()`. The internal callback `callchain_trace()` feeds PCs into `perf_callchain_store()`.

## Control Flow
Both user and kernel paths first refuse guest-state sampling, then invoke the respective architecture stack walker (`arch_stack_walk_user()` or `arch_stack_walk()`) with `callchain_trace()` as the callback.

## Dependencies
Depends on the generic perf callchain entry context, arm64 stack-walk implementations, and pointer-authentication aware unwinding support included via `<asm/pointer_auth.h>`.

## Integration Points
This is the arm64 glue used whenever perf needs sampled callchains from native tasks. It delegates nearly all unwinding detail to the architecture stack-walk layer.

## Risks
The file assumes stack-walk helpers produce sanitized PCs in the presence of arm64 pointer authentication and frame variation. Guest callchains are explicitly unsupported, so callers must not assume virtualization coverage.

## Test/Build Signals
No logs or tests here; guest-state short-circuiting is the only visible policy signal.
