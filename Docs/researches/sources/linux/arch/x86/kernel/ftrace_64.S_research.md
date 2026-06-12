# Research: sources/linux/arch/x86/kernel/ftrace_64.S

## Purpose
Implements the 64-bit assembly stubs for x86 ftrace, direct trampolines, and function graph return interception. It saves enough machine state to satisfy the x86-64 tracing ABI and exposes labeled regions that `ftrace.c` can copy into per-ops trampolines.

## Important APIs/Data Structures
- Macros `save_mcount_regs` and `restore_mcount_regs` encode the canonical way to build and tear down the tracing register frame.
- `ftrace_caller` and `ftrace_regs_caller` are the main entry points for non-regs and regs-aware tracing, with internal labels such as `ftrace_call`, `ftrace_regs_call`, and `ftrace_regs_caller_jmp` used by the C patcher.
- `ftrace_stub`, `ftrace_stub_graph`, and `ftrace_stub_direct_tramp` are the inert or direct-call fallbacks used when no active callback is installed.
- `return_to_handler` is the function-graph exit hook that hands a saved return path to `ftrace_return_to_handler()` and then returns to the original site via a retpoline-safe sequence.
- The file also contains the non-dynamic fallback `__fentry__` implementation used when `CONFIG_DYNAMIC_FTRACE` is disabled.

## Control Flow
For normal dynamic tracing, `ftrace_caller` saves the live register set into the ABI-defined frame, computes the traced IP and parent IP, loads the active `ftrace_ops`, and calls the current tracing callback through the patchable `ftrace_call` site before restoring state. `ftrace_regs_caller` does the heavier version: it preserves flags, fills a full `pt_regs`-compatible frame, lets the callback mutate RIP or request a direct call via `ORIG_RAX`, then restores registers and returns through either the original path or a direct callee. Function graph exit goes through `return_to_handler`, which snapshots a reduced frame, asks C code for the real return destination, and uses a retpoline-balanced return to avoid IBT and RSB issues.

## Dependencies
Depends on C tracing helpers, global tracer function pointers, stack/frame offset definitions, unwind-hint macros, and speculation-mitigation helpers. `ftrace.c` depends directly on the relative placement of several labels in this file when constructing x86-64 trampolines.

## Integration Points
This is the architecture hot path for x86-64 ftrace. Compiler-generated call sites land here when enabled, and the C backend patches both this file's internal call targets and copies parts of it into generated per-ops trampolines.

## Risks
The assembly is tightly coupled to both the C ABI and live text patching logic. Small instruction-layout changes can break trampoline copying, while any mistake in the restore path can corrupt flags, return addresses, or frame pointers across the whole kernel.

## Test/Build Signals
Build signals are successful assembly plus linkage of all referenced labels for dynamic and graph tracing modes. Runtime signals are stable tracing with correct `pt_regs` contents, functional direct-call trampolines, and no unwind or IBT-related failures on traced return paths.
