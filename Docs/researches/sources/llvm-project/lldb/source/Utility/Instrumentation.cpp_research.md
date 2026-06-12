# Research: sources/llvm-project/lldb/source/Utility/Instrumentation.cpp

## Purpose
`Instrumentation.cpp` implements scoped API instrumentation for LLDB. It emits signposts/log records around instrumented functions and tracks global boundary state on a per-thread basis.

## Important APIs/data structures
The main type is `instrumentation::Instrumenter`. File-level state includes thread-local `g_global_boundary` and a managed static `llvm::SignpostEmitter`. Key APIs are `Instrumenter::Instrumenter` and `Instrumenter::~Instrumenter`.

## Control flow
Constructing an `Instrumenter` records function metadata and decides whether this scope is a global boundary. Destruction closes the scope and emits completion information through signpost/log facilities. Thread-local state prevents nested scopes from all being treated as outer boundaries.

## Dependencies
The file depends on `Instrumentation.h`, `LLDBLog.h`, LLVM `Signposts`, and standard thread/limits/cstdio/cstdlib headers.

## Integration points
Instrumentation macros in public or internal APIs create `Instrumenter` objects to profile or trace LLDB activity. The emitted information integrates with LLVM signposts and LLDB logging categories.

## Risks
RAII correctness matters: missed destructor execution or moved scopes could unbalance instrumentation. Instrumentation must stay low overhead when disabled. Thread-local boundary state can produce confusing traces if scopes cross unusual threading boundaries.

## Test/build signals
`Instrumentation.cpp` is included in `lldbUtility`. Tests are mostly indirect through instrumentation-enabled builds, logging output, signpost availability, and no-op behavior when instrumentation is disabled.
