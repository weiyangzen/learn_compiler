# Research: sources/linux/arch/sparc/include/asm/ptrace.h

## Purpose
SPARC ptrace and register-state helpers that bridge `pt_regs`, thread flags, syscall state, and debugger-visible snapshots.

## Important APIs/Data Structures
- Key macros/constants: `arch_ptrace_stop_needed`, `arch_ptrace_stop`, `current_pt_regs`, `force_successful_syscall_return`, `user_mode`, `instruction_pointer`, `instruction_pointer_set`, `user_stack_pointer`, and 17 more.
- Exported or inline entry points: `flush_user_windows`, `profile_pc`, `regs_query_register_offset`, `regs_get_kernel_stack_nth`.
- Important data structures/types: `pt_regs`, `global_reg_snapshot`, `thread_info`, `global_pmu_snapshot`.

## Control Flow
The flow is register decoding and result encoding. Generic tracing, audit, seccomp, and restart logic call these helpers to identify whether a trap frame is a syscall frame, extract the syscall number or arguments, and mark success or failure by manipulating the architecture carry bits.

## Dependencies
- Direct includes: `<uapi/asm/ptrace.h>`, `<linux/compiler.h>`, `<linux/threads.h>`, `<asm/switch_to.h>`, `<asm/switch_to.h>`.
- UAPI coupling is explicit, so user-visible ABI drift matters.
- Several symbols are declarations only, so link-time satisfaction from other SPARC objects is required.

## Integration Points
It binds together ptrace, signal handling, syscall tracing, and perf/debug consumers that need consistent register-frame semantics.

## Risks
- Most symbols here are low-level ABI or MM contracts, so even small field or bit changes can silently break assembly code or generic helpers that assume exact layouts.
- The header is macro-heavy, which increases the chance of type surprises, double evaluation, or include-order coupling if callers are not disciplined.
- Trap-frame and register-window layout changes have especially high blast radius because both C and assembly code consume them.

## Test/Build Signals
This is a SPARC header with include guards and mostly compile-time surface area, so the first build signal is successful inclusion in the architecture objects that consume it. Any build or export step that checks UAPI compatibility is relevant because some definitions are shared with user space.
