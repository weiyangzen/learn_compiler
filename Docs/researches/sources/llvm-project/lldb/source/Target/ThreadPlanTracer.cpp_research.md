# Research: sources/llvm-project/lldb/source/Target/ThreadPlanTracer.cpp

## Purpose
`ThreadPlanTracer.cpp` implements tracing helpers for thread plans. The base tracer logs stack-frame context for trace stops, while the assembly tracer logs the current instruction, one ABI argument value, and changed registers.

## Important APIs and data structures
- `ThreadPlanTracer` stores `m_process`, `m_tid`, `m_enabled`, optional `m_stream_sp`, and a cached raw `m_thread` pointer.
- `GetLogStreamSP()` chooses the explicit stream or the target debugger's async output stream.
- `TracerExplainsStop()` claims trace stops only when tracing is enabled.
- `ThreadPlanAssemblyTracer` adds `m_disassembler_sp`, `m_intptr_type`, and `m_register_values`.
- `GetIntPointerType()` obtains a C unsigned integer type matching target pointer width from the scratch type system.

## Control flow
The base tracer resolves its thread lazily from the process thread list and logs frame zero to the selected stream. The assembly tracer lazily creates a disassembler plugin, reads up to 16 bytes from the current PC, decodes one instruction, and dumps it using debugger disassembly formatting. It then asks the ABI for one argument value, prints changed register values relative to the previous trace log, and flushes the stream. `TracingEnded()` clears cached register values.

## Dependencies
This file depends on debugger streams, disassembly, module and type-system facilities, ABI argument extraction, process memory reads, register contexts, section load lists, target architecture, thread state, `DataExtractor`, and LLDB logging.

## Integration points
Thread plans can attach tracers to produce trace-step output. The assembly tracer integrates with ABI plugins for argument presentation, disassembler plugins for instruction formatting, and register contexts for delta register dumps. The output stream ties into debugger async output unless the caller supplies one.

## Risks
`GetThread()` caches a raw thread pointer after looking up `m_tid`; stale thread lifetimes would be hazardous if the thread disappears. Instruction decoding reads a fixed 16-byte buffer, assuming that is enough for one instruction on supported targets. Register delta output depends on stable register indices between logs. Failure to get the scratch type system silently removes argument printing after logging an error.

## Test/build signals
Tests should cover base frame logging, assembly logging with and without a disassembler, memory-read failures, register-change filtering, ABI argument printing, and tracing start/end lifecycle. Build coverage includes Core, Symbol, Target, Utility, and ABI/disassembler plugin interfaces.
