# Research: sources/linux/arch/loongarch/kernel/mcount_dyn.S

## Purpose
Provides the dynamic-ftrace callsite trampolines used with patchable function entries on LoongArch, including optional register capture, function-graph tracing, and direct-call support.

## Important APIs/data structures
- `ftrace_caller`, `ftrace_regs_caller`, and `ftrace_common` are the main dynamic tracing entry points.
- `ftrace_regs_entry` constructs a `pt_regs`-like frame on the stack, optionally saving the full register set.
- `ftrace_graph_caller`, `return_to_handler`, and `ftrace_stub_direct_tramp` support graph tracing and direct calls.

## Control flow
- The compiler lands at a patchable entry with `t0` holding the parent return address and `ra` representing the traced callsite trampoline return.
- Entry code allocates a `PT_SIZE` frame, stores argument registers and metadata, then passes `ip`, `parent_ip`, the current `function_trace_op`, and the register frame into the current ftrace callback site.
- The common return path restores the live argument/frame-pointer state and either returns through the original caller or a direct-call target stored in `PT_R13`.
- Graph tracing uses `prepare_ftrace_return()` to replace the parent return address and later routes through `return_to_handler`.

## Dependencies
- LoongArch tracing ABI in `<asm/ftrace.h>` and register frame offsets from `<asm/stackframe.h>`.
- Generic ftrace infrastructure that patches `ftrace_call`/`ftrace_graph_call` sites and consumes the synthetic register frame.

## Integration points
- Used by the dynamic ftrace core and by module trampolines initialized from `module.c`.
- Supports `CONFIG_DYNAMIC_FTRACE_WITH_REGS`, `CONFIG_FUNCTION_GRAPH_TRACER`, and `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS` feature variants.

## Risks
- This path assumes exact compiler-emitted entry instruction shapes; drift between compiler flags and assembly expectations would break tracing.
- Partial register restoration is intentional; any new clobbers in this assembly must preserve that contract.

## Test/build signals
- Presence of separate `ftrace_regs_caller` and direct trampolines indicates multiple tracing modes are expected to be patched in at runtime.
- Successful builds depend on matching `PT_*` offsets and ftrace configuration.
- Runtime signals are correct dynamic patching, valid callchains, and no corruption on traced returns.
