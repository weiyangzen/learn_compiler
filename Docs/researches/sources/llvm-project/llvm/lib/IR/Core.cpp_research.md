# Research: sources/llvm-project/llvm/lib/IR/Core.cpp

Source group: `group-006347-95aa81714d74`
Grouped report: `Docs/researches/groups/group-006347-95aa81714d74_research.md`

## `sources/llvm-project/llvm/lib/IR/Core.cpp`
Purpose: this is the bulk of LLVM IR’s C API shim for `libLLVMCore`, translating opaque `LLVM*Ref` handles into C++ IR objects and exposing creation/query/mutation for contexts, modules, types, values, metadata, builders, passes, memory buffers, and threading.

Important symbols/configuration:
- `DEFINE_SIMPLE_CONVERSION_FUNCTIONS`, `wrap(...)`, `unwrap(...)` are the core ABI bridge.
- `initializeCore(PassRegistry&)` registers legacy core passes.
- `getGlobalContext()` and `LLVMGetGlobalContext()` provide the process-wide fallback context.
- Large enum/flag mappers convert C ABI enums to C++ enums: module flags, opcodes, GEP no-wrap flags, fast-math flags, atomic orderings/RMW ops.
- Builder entrypoints (`LLVMCreateBuilder*`, `LLVMBuild*`) are thin wrappers over `IRBuilder<>`.
- Debug-info C API now hardcodes “new debug info format” support: `LLVMIsNewDbgInfoFormat()` returns `true`; disabling it is `llvm_unreachable`.

Dependencies:
- Depends broadly on `llvm-c/*` ABI headers and most core IR classes: `Module`, `Type`, `Value`, `Instruction`, `IRBuilder`, `DebugInfoMetadata`, `Intrinsic`, `PassManager`, `MemoryBuffer`, `raw_ostream`, etc.
- Pulls in `Instruction.def` and `Value.def` for opcode/value-kind table generation.

Integration role:
- This is the stable C-facing façade used by non-C++ consumers, bindings, FFI layers, binary tooling, and frontends that must construct or inspect LLVM IR without depending on C++ APIs.
- It also centralizes several ABI-era compatibility choices, especially around opaque pointers, debug-info migration, and legacy pass-manager access.

Risks:
- Lifetime-sensitive string APIs are everywhere; callers must distinguish borrowed pointers from duplicated messages. `LLVMCreateMessage`/`LLVMDisposeMessage` define the owned-message contract.
- Several APIs hard abort on invalid state via `assert`/`llvm_unreachable`, so the C API is not fully defensive.
- Visible bug risk: `LLVMGetTarget()` returns `getTargetTriple().str().c_str()`, which is a pointer into a temporary string.
- Visible bug risk: `LLVMGetEnumAttributeValue()` returns `0` when `Attr.isEnumAttribute()` is true, which looks inverted relative to the function name.
- Opaque-pointer migration is encoded here: `LLVMPointerType()` ignores pointee type except for context selection, `LLVMPointerTypeIsOpaque()` always returns `true`, and typed pointers are rejected in `LLVMGetTypeKind()`.

Study notes:
- Read this as a taxonomy of the LLVM C API surface, not as deep IR logic.
- The most important patterns are handle conversion, enum translation, ownership/lifetime conventions, and how modern IR semantics are backported into the C ABI.
- For any specific API family, find the wrapper here, then map directly to the underlying C++ method it forwards to.
