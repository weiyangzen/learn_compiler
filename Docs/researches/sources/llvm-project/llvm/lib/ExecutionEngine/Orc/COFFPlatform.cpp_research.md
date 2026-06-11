# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/COFFPlatform.cpp

Source group: `group-006334-c5c339a9c33f`
Grouped report: `Docs/researches/groups/group-006334-c5c339a9c33f_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/COFFPlatform.cpp`
- Purpose: Implements ORC’s COFF platform layer for Windows-style JIT execution, including synthetic `__ImageBase` setup, per-`JITDylib` runtime wiring, runtime bootstrap, symbol lookup callbacks, initializer pushing, and object-section registration.
- Important symbols/configuration: `COFFHeaderMaterializationUnit` synthesizes a minimal PE/COFF header block and exports `__ImageBase`; `COFFPlatform::Create` validates supported triples, loads the ORC runtime archive, installs aliases, and seeds host dispatch symbols; `requiredCXXAliases` and `standardRuntimeUtilityAliases` define runtime-facing symbol remaps; `supportedTarget` currently accepts only `Triple::x86_64`.
- Dependencies: Uses `ObjectLinkingLayer`, `ExecutionSession`, `StaticLibraryDefinitionGenerator`, `COFFImportFileScanner`, `lookupAndRecordAddrs`, `jitlink::LinkGraph`, COFF object structs, SPS wrapper types, and `COFFVCRuntimeBootstrapper`. It also depends on executor-side wrapper functions such as `__orc_rt_coff_register_jitdylib`.
- Integration role: This is the main bridge between ORC core and the executor-side COFF runtime. The nested `COFFPlatformPlugin` hooks JITLink passes to associate header addresses with `JITDylib`s, preserve initializer sections, and register/deregister section ranges with the runtime.
- Risks: Architecture support is deliberately narrow; `notifyRemoving` is unimplemented and calls `llvm_unreachable`; multiple bootstrap/non-bootstrap branches mean ordering bugs are possible around VC runtime initialization and deferred `JDBootstrapStates`; several maps are shared across async paths and rely on `PlatformMutex` plus session-lock discipline.
- Study notes: Trace `setupJITDylib`, `associateRuntimeSupportFunctions`, and `bootstrapCOFFRuntime` together; the important lifecycle is synthetic header emission -> platform/runtime symbol association -> runtime bootstrap -> later per-object section registration and initializer discovery.
