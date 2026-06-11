# Research: sources/llvm-project/llvm/include/llvm-c/Core.h

Source group: `group-006148-a3a94e61d366`
Grouped report: `Docs/researches/groups/group-006148-a3a94e61d366_research.md`

## `sources/llvm-project/llvm/include/llvm-c/Core.h`
- Purpose: primary C ABI for LLVM IR construction, inspection, mutation, serialization, memory buffers, pass managers, and threading; it is the bridge for non-C++ consumers of `libLLVMCore` and adjacent IR-facing facilities.
- Important symbols/configuration: large stable enum surface (`LLVMOpcode`, `LLVMTypeKind`, `LLVMLinkage`, `LLVMCallConv`, `LLVMValueKind`, predicates, atomic orderings/RMW ops, fast-math flags, GEP no-wrap flags, `LLVMTailCallKind`); opaque refs come from `llvm-c/Types.h`; `LLVM_FOR_EACH_VALUE_SUBCLASS` drives the `LLVMIsA*` RTTI-style cast API.
- API shape: organized by IR ownership layers and lifetimes: contexts, modules, types, values, metadata, operand bundles, basic blocks, instructions, builders, memory buffers, pass managers. Many creation APIs have explicit dispose pairs (`LLVMContextDispose`, `LLVMDisposeModule`, `LLVMDisposeBuilder`, `LLVMDisposeMessage`, etc.).
- Dependencies: `Deprecated.h`, `ErrorHandling.h`, `ExternC.h`, `Visibility.h`, `Types.h`; exported functions use `LLVM_C_ABI`/`LLVM_C_EXTERN_C_BEGIN` for ABI visibility and C linkage.
- Integration role: this is the canonical header bindings target when embedding LLVM IR generation or analysis in C, Rust, Zig, Go, etc.; it exposes both high-level building APIs (`LLVMBuild*`) and low-level inspection/edit APIs (`LLVMGetOperand`, metadata access, instruction mutation).
- Risks: many APIs are type-sensitive but accept generic `LLVMValueRef`, so misuse is easy and usually detected only dynamically; several families are transitional or deprecated (`*InContext` replacing global-context APIs, `*2` replacing size-truncated variants, old debug intrinsic model vs “new debug info format” DbgRecords); enum numeric stability matters for FFI consumers, especially `LLVMOpcode`.
- Study notes: read it in layers rather than linearly: context/module ownership first, then type system, then value hierarchy, then builder/instruction APIs. Pay attention to modern replacements like `LLVMBuildLoad2`, `LLVMArrayType2`, `LLVMGetValueName2`, opaque pointer helpers, and DbgRecord APIs because they signal current IR model direction.
