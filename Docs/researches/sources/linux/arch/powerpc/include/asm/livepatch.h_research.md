# Research: sources/linux/arch/powerpc/include/asm/livepatch.h

## Purpose
Implements the PowerPC-specific thread-info initialization needed by kernel livepatch on 64-bit builds. It records a safe saved stack pointer boundary for transition and consistency checks.

## Important APIs/Data Structures
The only API is `klp_init_thread_info(struct task_struct *p)`. Under `CONFIG_LIVEPATCH_64` it sets `task_thread_info(p)->livepatch_sp` to `end_of_stack(p) + 1`; otherwise it is a no-op stub.

## Control Flow
Runtime control flow is trivial: task setup code calls the helper during thread-info initialization, and livepatch later consumes the saved stack boundary. On non-livepatch or unsupported builds, the helper compiles away.

## Dependencies
Dependencies are scheduler task structures and stack-layout helpers from `linux/sched.h` and `linux/sched/task_stack.h`. The logic also depends on the `STACK_END_MAGIC` comment contract that explains the `+ 1` adjustment.

## Integration Points
This file integrates with generic livepatch core code by filling in an architecture field that the core cannot infer itself.

## Risks
Risk is low but correctness-sensitive. A wrong stack-end convention would not fail loudly at build time, but could break task-stack safety checks in livepatch transitions.

## Test/Build Signals
Build signals are configuration-driven: compile with and without `CONFIG_LIVEPATCH_64`. Runtime validation should include livepatch task-consistency tests on 64-bit PowerPC.
