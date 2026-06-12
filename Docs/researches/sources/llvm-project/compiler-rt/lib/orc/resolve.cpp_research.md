# Research: sources/llvm-project/compiler-rt/lib/orc/resolve.cpp

## Purpose

`resolve.cpp` implements the generic lazy-stub resolver used by ORC reentry trampolines. It maps a calling stub address to a target implementation address by dispatching a lookup request to the JIT controller.

## Important APIs and Data Structures

It defines dispatch tag `__orc_rt_resolve_tag`, hidden resolver `__orc_rt_resolve(void *Caller)`, and internal failure handler `__orc_rt_resolve_fail`.

## Control Flow

Architecture reentry assembly passes the stub/caller address to `__orc_rt_resolve`. The resolver calls the controller with `SPSExpected<SPSExecutorSymbolDef>(SPSExecutorAddr)`. Dispatch errors or expected-value failures print a fatal message and abort. On success, the resolved `ExecutorSymbolDef` address is converted to `void *` and returned to the reentry trampoline.

## Dependencies

The file depends on `executor_symbol_def.h`, `jit_dispatch.h`, `wrapper_function_utils.h`, stdio, and the dispatch infrastructure declared in `common.h`.

## Integration Points

`sysv_reenter.arm64.S` and `sysv_reenter.x86-64.S` call this resolver to complete lazy binding. The JIT controller must service `__orc_rt_resolve_tag` and return an executor symbol definition.

## Risks

Resolution failure aborts the process. The caller address adjustment is architecture-stub-specific and happens in assembly, so resolver correctness depends on matching trampoline conventions. Symbol flags are not deeply inspected here; the returned address is trusted.

## Test and Build Signals

Build signals are a hidden resolver symbol and dispatch-tag linkage. Runtime signals include first-call lazy stubs transferring to resolved implementations and fatal diagnostics for unresolved stubs.
