# Research: sources/linux/arch/powerpc/kernel/trace/ftrace.c

## Purpose
Implements one PowerPC dynamic ftrace backend, including callsite validation, nop/call patching, optional out-of-line stubs, call-ops support, trampoline synthesis, and function-graph integration.

## Important APIs/data structures
- Callsite helpers:
  `ftrace_call_adjust()`, `ftrace_create_branch_inst()`, `ftrace_read_inst()`, `ftrace_validate_inst()`, `ftrace_modify_code()`.
- Trampoline/stub helpers:
  `find_ftrace_tramp()`, `ftrace_lookup_module_stub()`, `ftrace_get_call_inst()`, `ftrace_init_ool_stub()`, `ftrace_dyn_arch_init()`.
- Record update helpers:
  `ftrace_make_call()`, `ftrace_replace_code()`, `ftrace_init_nop()`, `ftrace_update_ftrace_func()`.
- Optional CALL_OPS support:
  `powerpc_rec_get_ops()`, `ftrace_rec_set_ops()`.
- Function graph hook:
  `ftrace_graph_func()`.

## Control flow
- Initialization path:
  `ftrace_dyn_arch_init()` emits small branch stubs in `.tramp.ftrace.*` that can reach `ftrace_call`/`ftrace_regs_call`, and tracks them in `ftrace_tramps[]`.
- Record setup path:
  `ftrace_init_nop()` validates the compiler-generated profiling sequence around each record, optionally installs an out-of-line stub, and converts the original callsite into a nop-equivalent state.
- Enable/disable/retarget path:
  `ftrace_replace_code()` iterates over records, decides whether each needs make-call/make-nop/modify-call, patches the call instruction or out-of-line stub accordingly, and updates per-record ops pointers when CALL_OPS is enabled.
- Module-load path:
  `ftrace_make_call()` initializes module callsites and out-of-line stubs.

## Dependencies
- Generic ftrace record iteration and update decisions.
- PowerPC text patching and branch encoding helpers.
- Optional module arch trampolines, patchable function entry behavior, and out-of-line stub reservation.
- Assembly entry points in `ftrace_entry.S` or equivalent trampolines.

## Integration points
- Works with compiler-generated profiling callsites and the PowerPC ftrace assembly entry stubs.
- Shares runtime patching infrastructure with static calls and other text modifiers.
- Function graph tracing updates the saved LR in pt_regs through the assembly/C handshake.

## Risks
- Instruction validation assumes exact compiler-emitted sequences and differs across 32-bit, `-mprofile-kernel`, patchable function entry, modules, and out-of-line mode.
- Stub reachability and branch-range calculations are critical; out-of-range targets without a suitable stub are hard failures.
- Incorrect callsite patching can break TOC restoration or unwind correctness.

## Test/build signals
- Build signals:
  feature branching for modules, patchable function entry, out-of-line tracing, CALL_OPS, direct calls, and function graph tracing.
- Runtime signals:
  explicit error logs on unexpected instructions, unreachable stubs, and failed code patching.
- Useful validation:
  dynamic ftrace enable/disable, module load/unload tracing, regs tracing, direct calls, out-of-line mode, and function-graph tracing.
