# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/MachOPlatform.cpp

Source group: `group-006336-c53b5633a1e4`
Grouped report: `Docs/researches/groups/group-006336-c53b5633a1e4_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/MachOPlatform.cpp`
- Purpose: large Mach-O platform support layer for ORC, handling platform bootstrap, Mach-O header synthesis, runtime symbol aliasing, initializer propagation, ObjC/Swift metadata registration, TLV fixes, symbol-table registration, and platform-section/unwind registration.
- Important symbols/config: `MachOPlatform::Create`, `setupJITDylib`, `MachOPlatformPlugin::modifyPassConfig`, bootstrap-only `MachOPlatformCompleteBootstrapMaterializationUnit`, `HeaderOptions`/`BuildVersionOpts`, `ObjCImageInfoFlags`, `MachOHeaderStartSymbol`, runtime wrapper-call addresses like `RegisterJITDylib`, `RegisterObjectSymbolTable`, `RegisterObjectPlatformSections`, `CreatePThreadKey`.
- Dependencies: ORC `ObjectLinkingLayer`, JITLink Mach-O edge kinds and sections, EH-frame support, wrapper-function call serialization (`SPS*` traits), Mach-O header builder, runtime archive generator, `ExecutionSession` dispatch handlers, and platform runtime symbols.
- Integration role: this is the Darwin-specific policy engine layered on top of generic object linking. It injects link passes, maintains JITDylib header/handle mappings, exposes runtime services (`rt_pushInitializers`, `rt_pushSymbols`), and registers object metadata with the ORC runtime.
- Risks: bootstrap phase is concurrency-sensitive and explicitly guarded by `ActiveGraphs`/`CV`; several behaviors depend on section-name conventions; ObjC image-info merging has policy-driven lossy normalization; TLV rewriting mutates content and edges in place; many paths assume only `aarch64` and `x86_64`.
- Study notes: read in this order: `Create` bootstrap comments, `MachOPlatformPlugin::modifyPassConfig`, `registerObjectPlatformSections`, then ObjC helpers; this file is mostly orchestration and runtime contract enforcement rather than plain file-format code.
