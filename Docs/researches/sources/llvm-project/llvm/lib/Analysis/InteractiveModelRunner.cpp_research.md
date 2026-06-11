# Research: sources/llvm-project/llvm/lib/Analysis/InteractiveModelRunner.cpp

Source group: `group-006255-844e6d873805`
Grouped report: `Docs/researches/groups/group-006255-844e6d873805_research.md`

## `sources/llvm-project/llvm/lib/Analysis/InteractiveModelRunner.cpp`
- Purpose: Implements an `MLModelRunner` backend that streams tensor observations to an external process over files/FDs and reads back a raw advice tensor.
- Important symbols/configuration: `InteractiveModelRunner` constructor wires `Logger`, input tensor buffers, inbound/outbound files, and `OutputBuffer`; `evaluateUntyped()` logs one observation, flushes it, then blocks until `OutputSpec.getTotalTensorBufferSize()` bytes are read; hidden CLI flag `-interactive-model-runner-echo-reply` dumps decoded reply data to `stderr`.
- Dependencies: `MLModelRunner`, `TensorSpec`, `Logger`, `LLVMContext` diagnostics, `sys::fs` file APIs, `raw_fd_ostream`, `tensorValueToString`.
- Integration role: Bridge between LLVM’s in-process ML model abstraction and an out-of-process host/agent that speaks the logger/tensor binary protocol.
- Risks: Reads until buffer is full with no framing/timeout; partial or stalled producer can hang compilation. Read errors emit a generic error and still return `OutputBuffer.data()`, so downstream users may see incomplete/stale output. Destructor assumes inbound FD ownership and closes it unconditionally.
- Study notes: The constructor mirrors the “no inference” path only for tensor buffer setup; inference itself is synchronous and side-effectful through `Log`.
