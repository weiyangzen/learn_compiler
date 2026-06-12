# Research: sources/linux/arch/arm64/kernel/ftrace.c

## Purpose
Provides the arm64 backend for dynamic ftrace, including call-site address adjustment, patching BL/NOP sequences, module-PLT mediation for out-of-range targets, and optional function-graph tracer wiring.

## Important APIs/Data Structures
Important helpers are `ftrace_call_adjust()`, `arch_ftrace_get_symaddr()`, `ftrace_update_ftrace_func()`, `ftrace_make_call()`, `ftrace_make_nop()`, `ftrace_modify_call()`, `arch_ftrace_update_code()`, and `prepare_ftrace_return()`. Data structures include `struct dyn_ftrace`, `struct plt_entry`, and the optional `fregs_offsets[]` table used by `ftrace_regs_query_register_offset()`.

## Control Flow
The file first normalizes compiler-specific patch sites for patchable-function-entry and BTI variants, then generates replacement instructions with `aarch64_insn_gen_*` helpers. For modules, `ftrace_find_callable_addr()` decides whether the direct BL range is sufficient or whether a module ftrace PLT must be used. Dynamic-ftrace-with-args additionally seeds per-callsite ops literals and may patch an initial `MOV X9, LR` before toggling the actual BL. Function-graph support either rewrites the return address in saved regs or toggles the graph caller branch in the common trampoline.

## Dependencies
Relies on `asm/insn.h` and `asm/text-patching.h` for safe instruction synthesis and writes, module arch PLT support, optional BTI decoding, and generic ftrace core facilities from `<linux/ftrace.h>`. Behavior varies significantly with `CONFIG_DYNAMIC_FTRACE_WITH_ARGS`, `CONFIG_DYNAMIC_FTRACE_WITH_CALL_OPS`, `CONFIG_MODULES`, and `CONFIG_FUNCTION_GRAPH_TRACER`.

## Integration Points
Hooks into generic ftrace enable/disable flows, module load paths, function-graph tracing, and the module PLT setup performed in arm64 module code. Its direct consumers are the tracing core and generated instrumentation call sites.

## Risks
Instruction-patching correctness is the main risk: the code must validate exact old encodings and accommodate BTI/preamble layout variants. Branch-range handling is architecture-specific, and missing or misplaced PLTs can make tracing fail only for some module placements. CALL_OPS mode also relies on literal placement assumptions around the compiler-emitted patch site.

## Test/Build Signals
The file is entirely build-feature driven; support is compiled in only for the matching tracing configs. Safety signals are runtime warnings for misaligned or unexpected patch sites and errors when module PLTs are unavailable.
