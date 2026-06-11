# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/RTDyldMemoryManager.h

Source group: `group-006194-7cf431fff6dc`
Grouped report: `Docs/researches/groups/group-006194-7cf431fff6dc_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/RTDyldMemoryManager.h`
- Purpose: public memory-manager interface layer for MCJIT/RuntimeDyld, bridging object loading, EH-frame registration, and symbol resolution.
- Class layout: `MCJITMemoryManager` extends `RuntimeDyld::MemoryManager` and adds the `ExecutionEngine*`-aware `notifyObjectLoaded`; `RTDyldMemoryManager` further mixes in `LegacyJITSymbolResolver`.
- Important APIs: `registerEHFramesInProcess`, `deregisterEHFramesInProcess`, `registerEHFrames`, `deregisterEHFrames`, `getSymbolAddressInProcess`, legacy `getSymbolAddress`, `findSymbol`, legacy logical-dylib lookup, `findSymbolInLogicalDylib`, `getPointerToNamedFunction`.
- Compatibility role: this header preserves older MCJIT/RuntimeDyld customization points while steering users toward `findSymbol`/`findSymbolInLogicalDylib` and `JITSymbol` flags instead of raw addresses.
- Dependencies: `llvm-c/ExecutionEngine.h` for C bindings, `JITSymbol`, `RuntimeDyld`, `CBindingWrapping.h`.
- ABI/tooling relevance: `DEFINE_SIMPLE_CONVERSION_FUNCTIONS` exposes `RTDyldMemoryManager` to the C API as `LLVMMCJITMemoryManagerRef`.
- Risks/study notes: the default `findSymbol*` methods treat addresses as strong exported symbols, which can misrepresent weak/non-exported semantics; legacy raw-address overrides remain available but are explicitly deprecated.
