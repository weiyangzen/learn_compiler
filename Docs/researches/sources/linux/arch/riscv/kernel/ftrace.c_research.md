# Research: sources/linux/arch/riscv/kernel/ftrace.c

## Purpose
Provides the RISC-V architecture backend for dynamic ftrace, direct call updates, and function graph tracing.

## Important APIs/Data Structures
- Code modification fencing: `ftrace_arch_code_modify_prepare()`, `ftrace_arch_code_modify_post_process()`, `arch_ftrace_update_code()`.
- Address helpers: `ftrace_call_adjust()`, `arch_ftrace_get_symaddr()`.
- Patch logic: `__ftrace_modify_call()`, `ftrace_make_call()`, `ftrace_make_nop()`, `ftrace_init_nop()`, `ftrace_modify_call()`.
- Call-ops support helpers: `riscv64_rec_get_ops()`, `ftrace_rec_set_ops()`, `ftrace_rec_set_nop_ops()`, `ftrace_rec_update_ops()`.
- Global target pointer `ftrace_call_dest`.
- Graph tracing hooks: `prepare_ftrace_return()`, `ftrace_graph_func()`.

## Control Flow
Dynamic ftrace serializes text modifications with `text_mutex`, computes AUIPC/JALR patch sequences, validates the expected instruction stream when necessary, and writes new instructions through `patch_insn_write()` before flushing icache. Call-site metadata is optionally rewritten to point at per-site `ftrace_ops`. For graph tracing, return addresses are redirected to `return_to_handler` only when the graph core accepts the frame. Updating the global tracer callback uses memory barriers and synchronous IPIs so CPUs observe the new destination safely.

## Dependencies
Depends on the architecture text-patching layer in `patch.c`, cache flush helpers, generic ftrace core data structures, and assembly stubs in `mcount*.S`.

## Integration Points
Bridges the generic ftrace framework to RISC-V instruction encoding and patching rules. It relies on `_mcount`/`ftrace_caller` assembly conventions and shares `text_mutex` behavior with other text patch users such as jump labels and kprobes.

## Risks
- Instruction encoding and site validation must match compiler-emitted prologues exactly.
- Ftrace updates are concurrent with live execution; ordering, icache flush, and stop-machine assumptions are critical.
- `CALL_OPS` and direct-call modes add extra site-local metadata that patch logic must keep coherent.

## Test/Build Signals
- Feature spread across `CONFIG_DYNAMIC_FTRACE`, `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS`, `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, and `CONFIG_FUNCTION_GRAPH_TRACER`.
- Runtime signals include successful nop-to-call transitions, graph hooks, and clean icache synchronization.
