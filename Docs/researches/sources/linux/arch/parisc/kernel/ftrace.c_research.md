# Research: sources/linux/arch/parisc/kernel/ftrace.c

## Purpose
`ftrace.c` implements PA-RISC support for function tracing, function-graph tracing, dynamic ftrace text patching, and the kprobes-on-ftrace fast path.

## Important APIs/data structures
- `ftrace_function_trampoline()`: main assembly-visible trampoline invoked from instrumented functions.
- `ftrace_func`: current function-trace callback, updated by `ftrace_update_ftrace_func()`.
- `ftrace_graph_enable`: static key gating return-hook logic for function graph tracing.
- `prepare_ftrace_return()`: rewrites the saved return pointer to `parisc_return_to_handler`.
- Dynamic patch helpers:
  - `ftrace_call_adjust()`
  - `ftrace_make_call()`
  - `ftrace_make_nop()`
- Kprobe integration:
  - `kprobe_ftrace_handler()`
  - `arch_prepare_kprobe_ftrace()`

## Control flow
- Normal tracing flow: an instrumented function enters `ftrace_function_trampoline()`, which calls `ftrace_func(self_addr, parent, function_trace_op, fregs)`.
- If function graph tracing is enabled, the trampoline computes the stack slot holding `%rp`, verifies it still matches `parent`, and then `prepare_ftrace_return()` swaps that return address to `parisc_return_to_handler`.
- Dynamic ftrace patching writes a PA-RISC trampoline sequence into the NOP-filled patchable area before the callsite:
  - `ftrace_make_call()` first copies existing instructions and verifies they are all `INSN_NOP`.
  - It then patches in a 32-bit or 64-bit trampoline, with a separate unaligned 64-bit form when `rec->ip & 0x4`.
  - `ftrace_make_nop()` restores the site back to NOPs.
- Kprobes-on-ftrace reuses the ftrace path to avoid breakpoint traps: `kprobe_ftrace_handler()` checks recursion, resolves the active kprobe from `ip`, runs pre/post handlers, and advances `regs->iaoq[]`.

## Dependencies
- Generic kernel tracing APIs from `linux/ftrace.h`, `linux/kprobes.h`, `linux/jump_label.h`.
- PA-RISC text patching helpers: `__patch_text()`, `__patch_text_multiple()`.
- PA-RISC ABI constants from `asm/ftrace.h`, `asm/assembly.h`.
- `dereference_function_descriptor()` on 64-bit to obtain callable text addresses.

## Integration points
- Generic ftrace infrastructure calls `ftrace_update_ftrace_func()`, `ftrace_make_call()`, and `ftrace_make_nop()`.
- Function graph tracing toggles the `ftrace_graph_enable` static key through `ftrace_enable_ftrace_graph_caller()` / `ftrace_disable_ftrace_graph_caller()`.
- Kprobes can route through `kprobe_ftrace_handler()` when `CONFIG_KPROBES_ON_FTRACE` is enabled, reducing trap overhead compared with breakpoint-based kprobes.

## Risks
- Dynamic patching assumes the patchable area still contains NOPs; any unexpected instruction sequence returns `-EINVAL`.
- The 64-bit trampoline generation depends on function descriptor semantics and alignment-specific encodings; mistakes here would branch to the wrong address or corrupt `%sp`/`%r1`.
- Graph tracing only hooks returns if the computed stack `%rp` slot matches `parent`; stack-layout drift would silently disable the graph hook for that frame.
- The kprobe fast path has recursion and reentry constraints; mishandling `current_kprobe` or register queue updates would destabilize exception handling.

## Test/build signals
- Feature-gated by `CONFIG_DYNAMIC_FTRACE`, `CONFIG_FUNCTION_GRAPH_TRACER`, and `CONFIG_KPROBES_ON_FTRACE`.
- Contains `BUILD_BUG_ON()` checks to ensure generated trampoline arrays fit `FTRACE_PATCHABLE_FUNCTION_SIZE`.
- Runtime validation signals are successful enabling/disabling of ftrace/graph tracing, clean kprobes-on-ftrace operation, and absence of patch-text faults.
