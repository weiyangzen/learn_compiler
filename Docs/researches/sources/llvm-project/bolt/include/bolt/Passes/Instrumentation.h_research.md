# Research: sources/llvm-project/bolt/include/bolt/Passes/Instrumentation.h

## Purpose
Declares the instrumentation pass that rewrites a binary to collect execution counters and emit an fdata profile at runtime. It instruments branches, calls, leaf nodes, and indirect-call targets and packages metadata for the instrumentation runtime.

## Important APIs/Data Structures
`Instrumentation` owns an `InstrumentationSummary`, string-table mapping from functions to names, a mutex for function descriptions, counter stats, and pointers to auxiliary indirect-call handler functions. It defines worklists for splitting critical edges and carrying instrumentation snippets.

## Control Flow
`runOnFunctions()` performs the first instrumentation step over all functions. Per-function instrumentation creates metadata descriptions, inserts counter snippets or indirect target handlers, defers critical-edge splitting while iterating, then creates auxiliary functions and sets up the runtime library.

## Dependencies
Depends on `BinaryPasses.h`, `InstrumentationSummary.h`, LLVM `RWMutex`, target code snippets from `MCPlusBuilder`, runtime support in `runtime/instr.cpp`, and BOLT binary data registration.

## Integration Points
Produces metadata consumed by the instrumentation runtime and later profile readers. It changes CFG edges and calls, links a runtime library into the output binary, and uses string-table indices to compact runtime metadata.

## Risks
Instrumentation changes executable code and must preserve branch/call semantics while adding counters. Critical-edge splitting during iteration is deferred to avoid invalidating traversals, and thread-safe metadata creation is necessary under parallel function processing.

## Test/Build Signals
Signals include emitted runtime library data, nonzero branch/direct-call/leaf-node counters, generated fdata after running the instrumented binary, and correct metadata sizes from `getFDSize()`.
