# Research: sources/linux/tools/perf/util/thread-stack.c

## Purpose
Maintains synthesized per-thread call stacks from branch/call/return samples and emits paired call-return records for analysis/export.

## Important APIs/Data Structures
- Primary symbols visible in this file: retpoline_state_t, thread_stack_entry, call_path, thread_stack, call_return_processor, comm, branch_stack, machine, call_return, branch_entry, ip_callchain, symbol, perf_sample, addr_location, call_path_root, thread_stack__per_cpu(), thread_stack__grow(), thread_stack__init().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
Events push calls, pop matching returns, handle trace begin/end and retpoline cases, flush unmatched calls, and can synthesize callchains or branch stacks from the maintained state.

## Dependencies
- Direct includes observed in the file: <linux/rbtree.h>, <linux/list.h>, <linux/log2.h>, <linux/zalloc.h>, <errno.h>, <stdlib.h>, <string.h>, "thread.h", "event.h", "machine.h", "env.h", "debug.h", "symbol.h", "comm.h", "call-path.h", "thread-stack.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
It attaches thread_stack state to struct thread and cooperates with comm, machine, symbol, call-path, branch-stack, and database-export code.

## Risks
Mispredicted branches, missing returns, retpolines, kernel/user transitions, per-CPU stacks, and bounded growth can all produce subtly wrong call pairing.

## Test/Build Signals
- Use perf script/report workloads with LBR call stacks, missing call/return edges, retpolines, trace begin/end records, and database export to validate depth and flags.
