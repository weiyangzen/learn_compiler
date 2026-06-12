# Research: sources/linux/arch/s390/kernel/ftrace.c

## Purpose
Implements the s390 backend for dynamic function tracing, including text patching for callsites, legacy hotpatch trampolines, function-graph tracing, and kprobes-on-ftrace integration.

## Important APIs/Data Structures
- `ftrace_need_init_nop()`: reports whether callsites need per-record trampoline initialization on hardware without sequential-instruction patching.
- `ftrace_init_nop()`: allocates and populates a `struct ftrace_hotpatch_trampoline` for one trace record.
- `ftrace_modify_call()`, `ftrace_make_nop()`, `ftrace_make_call()`: patch live callsites or trampoline targets.
- `ftrace_update_ftrace_func()`, `arch_ftrace_update_code()`, `ftrace_arch_code_modify_post_process()`: update global tracer targets and synchronize text changes.
- `ftrace_graph_func()`: rewrites the saved return address to `return_to_handler` for graph tracing.
- `kprobe_ftrace_handler()` and `arch_prepare_kprobe_ftrace()`: reuse ftrace callsites for probes when enabled.
- `struct ftrace_insn` models the six-byte `brcl/brasl` instruction encoding.

## Control Flow
- Callsite setup branches on `cpu_has_seq_insn()`: newer CPUs patch callsites directly, older ones use per-callsite trampolines populated in executable memory.
- Trampoline initialization verifies the compiler-emitted nop sequence (`brcl 0,0`) before writing replacement code, then redirects the callsite displacement to the trampoline.
- Live enabling/disabling either swaps between `brasl` and `brcl 0,0` or toggles the branch mask field for hotpatch-style callsites.
- After text modification, `text_poke_sync()` or `text_poke_sync_lock()` is used so all CPUs observe new instructions.
- Function-graph tracing intercepts return addresses only when tracing is active and not paused.
- Kprobes-on-ftrace translates ftrace register frames into `pt_regs`, runs pre/post handlers, and avoids recursion with ftrace recursion locks.

## Dependencies
- Depends on `asm/text-patching.h`, `asm/cacheflush.h`, and `asm/set_memory.h` for safe executable-text updates.
- Uses `execmem` for allocating executable hotpatch trampolines.
- Integrates with `mcount.S` trampoline entry code, `ftrace.h` layout definitions, `entry.h`, nospec branch handling, and generic ftrace/kprobe core APIs.

## Integration Points
- Compiler-emitted tracing callsites and linker-provided hotpatch trampoline sections are the inputs this backend manipulates.
- Module tracing uses the same logic but consumes module-owned trampoline pools instead of the vmlinux pool.
- The backend cooperates with speculative-execution mitigation logic by selecting either direct-branch or expoline-based shared trampolines.

## Risks
- Text patching is guarded by byte-for-byte verification; if callsite bytes differ from expectation, tracing fails rather than patching unsafe text.
- The code relies on exact six-byte instruction encodings and eight-byte callsite alignment.
- Older CPUs need per-callsite executable trampolines, which increases statefulness and the chance of module/vmlinux pool exhaustion.
- Recursion handling in the kprobe-ftrace path is essential; missing unlocks or wrong status transitions would deadlock tracing or corrupt probe state.

## Test/Build Signals
- Build signals include use of `CONFIG_FUNCTION_GRAPH_TRACER`, `CONFIG_KPROBES_ON_FTRACE`, and `CONFIG_EXPOLINE` feature branches.
- Runtime validation comes from enabling/disabling ftrace, graph tracing, and kprobes on s390 kernels without instruction corruption.
- There are no standalone tests here; failures usually manifest as `-EINVAL` during patching, missing trace callbacks, or bad return-address handling.
