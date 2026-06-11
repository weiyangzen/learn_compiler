# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/EHFrameRegistrationPlugin.cpp

Source group: `group-006334-c5c339a9c33f`
Grouped report: `Docs/researches/groups/group-006334-c5c339a9c33f_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/EHFrameRegistrationPlugin.cpp`
- Purpose: Registers `.eh_frame` ranges with runtime support so unwinding works for JITed code, and deregisters them when allocations are released.
- Important symbols/configuration: `Create` resolves bootstrap symbols `RegisterEHFrameSectionAllocActionName` and `DeregisterEHFrameSectionAllocActionName`; `modifyPassConfig` strips MachO compact unwind sections pre-prune, then adds a post-fixup pass that locates the `.eh_frame` section and appends matching register/deregister alloc actions.
- Dependencies: `JITLink` EH-frame helpers, shared MachO object-format names, and ORC runtime bridge bootstrap symbols.
- Integration role: Generic JITLink plugin for unwind metadata lifecycle, independent of debugger/profiler plugins.
- Risks: Behavior depends on `getEHFrameSection(G)` finding a usable section; MachO handling is opinionated and removes compact-unwind data rather than coexisting with it.
- Study notes: Small file, but important for exception handling and stack unwinding. It is a clean example of using alloc actions for paired registration/deregistration.
