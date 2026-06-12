# Research: sources/llvm-project/lldb/include/lldb/Target/ThreadPlanTracer.h

## Purpose

`ThreadPlanTracer.h` declares tracing helpers that log thread-plan execution progress, including an assembly-level tracer that can disassemble and record register values.

## Important APIs and Data Structures

- `ThreadPlanTracer` owns tracing enablement, output stream, thread pointer, process reference, and TID.
- `ThreadPlanTracerStyle` distinguishes location, state-change, frame-check, and Python tracing styles.
- APIs include `EnableTracing()`, `TracingEnabled()`, `TracingStarted()`, `TracingEnded()`, `Log()`, `GetThread()`, and private `TracerExplainsStop()`.
- `ThreadPlanAssemblyTracer` adds disassembler, pointer type, register-value vector, and data buffer state.

## Control Flow

Tracing starts and ends through `EnableTracing()`, which invokes lifecycle hooks on state transitions. `ThreadPlan` can call the protected/private tracing path to log progress and determine whether tracing explains a stop. Assembly tracing lazily obtains disassembly and register context data before logging.

## Dependencies

The header depends on `Thread`, `Process`, `TaggedASTType`, `RegisterValue`, stream shared pointers, disassembler/data-buffer forward declarations, and LLDB private types.

## Integration Points

`ThreadPlan` is a friend and can drive trace logging. The assembly tracer integrates with disassembly, type systems, register reads, and LLDB streams/logging.

## Risks

The tracer stores a raw `Thread *`; lifecycle must keep it valid or use TID/process recovery. Assembly tracing can be expensive and must avoid changing execution state while inspecting registers.

## Test/Build Signals

Signals include trace enable/disable hooks firing once per transition, readable instruction trace output, no crashes when tracing ends, and successful builds with disassembler/type dependencies.
