# Research: sources/linux/arch/mips/kernel/mcount.S

## Purpose
This assembly file provides the MIPS `_mcount` implementation used by function tracing and function-graph tracing. It saves the minimal register set around tracing callbacks, exposes the dynamic-ftrace patch points, and implements the return trampoline that graph tracing uses to regain control at function exit.

## Important APIs/Data Structures
- Primary symbols are `_mcount`, `ftrace_caller`, `ftrace_call`, `ftrace_graph_call`, `ftrace_graph_caller`, and `return_to_handler`.
- Macros `MCOUNT_SAVE_REGS` and `MCOUNT_RESTORE_REGS` define the ABI-preserving save set.
- `MCOUNT_RA_ADDRESS_REG` documents the GCC `-mmcount-ra-address` calling convention using register `$12`.

## Control Flow
- In dynamic-ftrace builds, `_mcount` initially branches to `ftrace_stub`; `ftrace.c` patches the site so execution falls through the real tracing path in `ftrace_caller`.
- The tracing path saves registers, computes the callsite address, and jumps through the patchable `ftrace_call` slot to the current trace function.
- Function-graph tracing optionally branches through `ftrace_graph_caller`, which computes the parent return-address location and calls `prepare_ftrace_return`.
- On function return, `return_to_handler` calls `ftrace_return_to_handler`, restores the real parent address into `ra`, and resumes execution.

## Dependencies
- Tightly coupled to `ftrace.c`, which patches `ftrace_call`, `ftrace_graph_call`, and the initial `_mcount` branch.
- Uses stackframe offsets from `<asm/stackframe.h>` and tracing ABI definitions from `<asm/ftrace.h>`.

## Integration Points
- Instrumented kernel code emits calls to `_mcount`; this file is therefore on every traced function entry.
- It is the assembly half of both normal function tracing and the graph-tracing return-hook protocol.

## Risks
- Any ABI mistake here affects every instrumented function in the kernel.
- The logic must match compiler-emitted callsite patterns and the runtime patching assumptions in `ftrace.c`.

## Test/Build Signals
- Successful function tracing, graph tracing, and return tracing are the primary runtime signals.
- Build coverage depends on `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FUNCTION_GRAPH_TRACER`, and compiler support for the expected MIPS mcount conventions.
