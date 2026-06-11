# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/WrapperFunctionUtils.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Shared/WrapperFunctionUtils.h`
Purpose: implements the C++ wrapper around ORC’s C wrapper-function ABI, including buffers, call helpers, handler adapters, method wrappers, and serializable batched calls. Important symbols/config: `WrapperFunctionBuffer`, `WrapperFunction<...>`, `MethodWrapperHandler`, `WrapperFunctionCall`, and result serializer/deserializer helpers are the core abstractions. Dependencies/integration: this layer sits on SPS, `ExecutorAddr`, and LLVM `Error`/`Expected`, and is reused by EPC, allocation actions, and bootstrap services. Risks/study notes: ownership rules around out-of-band errors and `release()` are subtle; this file is a key ABI surface and comments note some transitional APIs slated for removal.
