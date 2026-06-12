# Research: sources/linux/arch/s390/include/asm/ftrace.h

## Purpose
Declares the s390 ftrace architecture contract: call-site patch sizes, return-address recovery, register extraction helpers, and optional direct-call/hotpatch support.

## Important APIs/data structures
Key items are `MCOUNT_INSN_SIZE`, `ftrace_caller`, `ftrace_func`, `return_address()`, `arch_ftrace_get_regs()`, `ftrace_regs_set_instruction_pointer()`, `arch_ftrace_set_direct_caller()`, and the assembly macros `FTRACE_GEN_MCOUNT_RECORD` and `FTRACE_GEN_NOP_ASM`. `struct dyn_arch_ftrace` is intentionally empty.

## Control flow
Runtime flow centers on trampoline execution: instrumented functions land in `ftrace_caller`, arch helpers expose or modify saved `pt_regs`, and optional direct-call support stores a target address in the regs scratch area so the trampoline can distinguish direct from generic tracing.

## Dependencies
Depends on `asm/stacktrace.h` and `linux/ftrace_regs.h`, and is heavily shaped by `CONFIG_DYNAMIC_FTRACE_WITH_DIRECT_CALLS`, `CONFIG_FUNCTION_TRACER`, and `CC_USING_HOTPATCH`.

## Integration points
Consumed by the generic ftrace core, s390 module hotpatch reservation code, perf’s ftrace-reg sampling path, and kprobes-on-ftrace support. It also aligns with linker-side trampoline reservation in `asm/ftrace.lds.h`.

## Risks
Patch-size constants and trampoline layout must exactly match the generated instruction stream. Any mismatch between saved-register interpretation and actual trampoline state can break graph tracing, perf samples, or direct-call dispatch in ways that look like random control-flow corruption.

## Test/build signals
Signals include successful builds with and without hotpatch/direct-call configs, module builds reserving trampoline space, and runtime validation through function tracing, graph tracing, and ftrace-based kprobe paths. The header itself exports no self-test.
