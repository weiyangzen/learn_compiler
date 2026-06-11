# Research: sources/llvm-project/llvm/include/llvm/Analysis/TensorSpec.h

Source group: `group-006163-537902d015ad`
Grouped report: `Docs/researches/groups/group-006163-537902d015ad_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/TensorSpec.h`
- **Purpose:** Defines a compact tensor schema object used by LLVM’s ML/TF-related utilities: tensor name, port, shape, element type, element count, and byte size.
- **Important symbols/configuration:** `SUPPORTED_TENSOR_TYPES(M)` macro lists supported C++ storage types and drives `TensorType` enum plus `TensorSpec::getDataType<T>()` specializations. Core APIs are `createSpec<T>()`, `getElementCount()`, `getElementByteSize()`, `getTotalTensorBufferSize()`, `toJSON()`, `tensorValueToString()`, and `getTensorSpecFromJSON()`.
- **Dependencies:** JSON forward declarations, `LLVMContext`, `StringMap`, `llvm-config.h`, and ABI export macros.
- **Integration role:** Used as the schema layer for model inputs/outputs, training logs, and TFLite evaluation APIs. It bridges raw tensor bytes with typed metadata and JSON serialization.
- **Risks:** Type support is intentionally closed over the macro list; unsupported element types fail at specialization level. `shape` is trusted as provided here; validation logic is not visible in this header. Correctness of byte interpretation depends on host/evaluator type-size and encoding compatibility.
- **Study notes:** The macro-driven type list is the central extensibility point. Equality is structural over name/port/type/shape, not element count or byte size directly.
