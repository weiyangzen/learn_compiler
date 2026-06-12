# Research: sources/linux/arch/x86/kernel/ftrace.c

## Purpose
Implements x86-specific dynamic ftrace text patching, trampoline construction, and function-graph glue. It is responsible for replacing `mcount`/`fentry` call sites with NOPs or calls, building per-`ftrace_ops` executable trampolines on x86-64, and redirecting function returns for graph tracing.

## Important APIs/Data Structures
- `ftrace_arch_code_modify_prepare()` and `ftrace_arch_code_modify_post_process()` bracket batched text modifications under `text_mutex`.
- `ftrace_make_nop()`, `ftrace_make_call()`, `ftrace_replace_code()`, and `arch_ftrace_update_code()` are the core call-site patching entry points.
- On x86-64, `create_trampoline()`, `arch_ftrace_update_trampoline()`, and `arch_ftrace_trampoline_free()` manage executable per-ops trampolines allocated via `execmem`.
- `ftrace_enable_ftrace_graph_caller()`, `ftrace_disable_ftrace_graph_caller()`, and `prepare_ftrace_return()` connect function graph tracing to the assembly stubs.
- Helper logic such as `ftrace_verify_code()`, `addr_from_call()`, and `static_tramp_func()` validate and introspect patched instruction streams.

## Control Flow
Dynamic tracing starts by verifying existing instruction bytes at each call site, then batching the replacement of NOPs with calls or vice versa. Global ftrace callback updates patch the shared `ftrace_call` and `ftrace_regs_call` targets directly. On x86-64, each `ftrace_ops` may receive a private trampoline built by copying a slice of the assembly caller stub, patching the embedded `ftrace_ops` reference and callback call, and marking the memory RX. Function graph tracing separately switches the graph call site between a real graph trampoline and a stub, while return handling overwrites the saved return address with `return_to_handler` when `function_graph_enter*()` accepts the frame.

## Dependencies
Depends on generic ftrace core data structures, x86 text-patching helpers, instruction-generation helpers from `asm/text-patching.h`, executable memory allocation, module/livepatch text permission coordination, and assembly entry points defined in `ftrace_32.S` or `ftrace_64.S`.

## Integration Points
This file is the x86 backend for the generic ftrace framework. It patches sites discovered by the ftrace core, exposes trampoline introspection for tooling and direct-call logic, and coordinates with the assembly stubs that actually marshal call-site state into C callbacks.

## Risks
The code rewrites live kernel text, so stale expectations, wrong instruction sizes, or incorrect trampoline offsets can crash the kernel immediately. The x86-64 trampoline copier is especially layout-sensitive because it assumes specific label distances inside the assembly stubs remain stable.

## Test/Build Signals
Build signals are successful linkage against the expected assembly labels and executable memory APIs. Runtime signals include clean ftrace enable/disable cycles, absence of `ftrace_bug()` reports or verification WARNs, and functioning graph tracing and per-ops trampolines on x86-64.
