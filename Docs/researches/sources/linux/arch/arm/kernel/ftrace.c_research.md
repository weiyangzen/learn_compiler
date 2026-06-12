# Research: sources/linux/arch/arm/kernel/ftrace.c

## Purpose
Implements ARM-specific dynamic ftrace code patching, function-call site rewriting, and function-graph return preparation.

## Important APIs/Data Structures
Key entry points are `arch_ftrace_update_code`, `ftrace_update_ftrace_func`, `ftrace_make_call`, `ftrace_make_nop`, `ftrace_modify_call`, `ftrace_enable_ftrace_graph_caller`, and `ftrace_disable_ftrace_graph_caller`. Uses `struct dyn_ftrace`, optional `rec->arch.mod`, ARM branch encoders from `insn.c`, and text patching helpers.

## Control Flow
Global enable/disable uses `stop_machine()` to patch all sites safely. Individual records are converted between `NOP` and `BL` encodings with `ftrace_modify_code()`, which optionally validates existing instructions before calling `__patch_text()`. Module call sites may request PLT veneers when direct branches are out of range. Function-graph support rewrites the dedicated graph-caller trampoline and `prepare_ftrace_return()` redirects return addresses to `return_to_handler`.

## Dependencies
Depends on low-level text patching, cache/TLB flush helpers, ARM opcode translation macros, optional module PLT support, and the assembly trampolines in `entry-ftrace.S`.

## Integration Points
Connects generic ftrace core to ARM instruction encoding and module-branch range limits. It is also coupled to `module-plts.c` for out-of-range tracing calls.

## Risks
Runtime text mutation is sensitive to instruction encoding, stop-machine ordering, and init-text special cases. Incorrect patching can corrupt live kernel text or break tracing return flow.

## Test/Build Signals
Working dynamic ftrace enable/disable, module tracing, and function-graph tracing are the runtime signals. Failures tend to surface as patch validation errors or crashes in traced code.
