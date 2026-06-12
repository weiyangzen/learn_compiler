# Research: sources/linux/arch/powerpc/kernel/trace/ftrace_64_pg.c

## Purpose
Implements the PPC64 page-granular dynamic ftrace backend used when the kernel is not built with `-mprofile-kernel` or patchable function entry, handling long-branch trampolines, module trampolines, call/nop conversion, graph tracing, and optional regs/direct-call support.

## Important APIs/data structures
- Instruction helpers:
  `ftrace_call_replace()`, `ftrace_modify_code()`, `test_24bit_addr()`, `find_bl_target()`.
- Trampoline handling:
  `find_ftrace_tramp()`, `add_ftrace_tramp()`, `setup_mcount_compiler_tramp()`, `ftrace_dyn_arch_init()`.
- Runtime patchers:
  `ftrace_make_nop()`, `ftrace_make_call()`, `ftrace_modify_call()`, `ftrace_update_ftrace_func()`.
- Graph support:
  `ftrace_enable_ftrace_graph_caller()`, `ftrace_disable_ftrace_graph_caller()`, `prepare_ftrace_return()`.

## Control flow
- Initialization sets up a small set of reachable branch trampolines in `.tramp.ftrace.*` that branch via kernel TOC to `ftrace_caller` or `ftrace_regs_caller`.
- To disable tracing at a site, `ftrace_make_nop()` either patches a direct `bl` to a nop, handles a kernel long-branch trampoline path, or converts module callsites into a TOC-safe nop sequence.
- To enable tracing, `ftrace_make_call()` patches the callsite directly if within REL24 range; otherwise it branches to a compiler or module trampoline.
- `ftrace_modify_call()` retargets dynamic ftrace callbacks, with special handling when old/new targets use trampolines.
- Function-graph control toggles the branch at `ftrace_graph_call` between stub and real graph caller.

## Dependencies
- PPC64-only ABI assumptions around TOC restoration and compiler-generated long-branch trampolines.
- Module trampoline discovery via `module_trampoline_target()`.
- Assembly entry code in `ftrace_64_pg_entry.S`.

## Integration points
- Selected by the trace makefile for certain PPC64 build configurations.
- Cooperates with compiler long-branch trampolines, module arch trampolines, and generic ftrace record management.

## Risks
- Heavily dependent on exact PPC64 callsite and trampoline instruction sequences; unexpected compiler output is rejected.
- TOC preservation constraints make nop conversion different from PPC32 or shared backends.
- Limited number of usable trampolines means range and placement assumptions matter.

## Test/build signals
- Build signals:
  PPC64-specific backend with conditional module, regs, direct-call, and graph-tracing logic.
- Runtime signals:
  detailed error logs on bad opcode sequences, missing trampolines, or out-of-range branches.
- Useful validation:
  PPC64 dynamic ftrace on core kernel and modules, graph tracing, direct-call mode, and long-branch trampoline rewriting.
