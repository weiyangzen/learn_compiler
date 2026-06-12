# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/InferiorCallPOSIX.cpp

## Purpose
`InferiorCallPOSIX.cpp` implements helper calls that execute POSIX `mmap` and `munmap` inside the inferior process. LLDB uses these to allocate or free memory in the target address space.

## Important APIs/data structures
It implements `InferiorCallMmap` and `InferiorCallMunmap`. Key objects are `ThreadPlanCallFunction`, `EvaluateExpressionOptions`, `SymbolContextList`, `CompilerType`, and platform-provided `MmapArgList`.

## Control flow
Each function selects an expression execution thread, finds the symbol (`mmap` or `munmap`) in target images, configures expression options, constructs a call plan, and runs it on the selected frame. `mmap` translates LLDB protection flags to POSIX `PROT_*` flags and validates failure sentinel return values.

## Dependencies
It depends on target, symbol, expression, platform, and value-object APIs. POSIX constants come from `<sys/mman.h>` when `LLDB_ENABLE_POSIX` is enabled, otherwise fallback defines are used.

## Integration points
Process plugins call these helpers when they need target-side memory for JIT code, expression evaluation, or utility buffers.

## Risks
The helper depends on usable symbols and a viable execution thread. Inferior calls can perturb process state, hang, hit target breakpoints if options are wrong, or fail on hardened runtimes.

## Test/build signals
Expression-evaluation and inferior-call tests exercise this path. Build signals include correct linkage to `lldbExpression`, `lldbTarget`, `lldbSymbol`, and `lldbValueObject`.
