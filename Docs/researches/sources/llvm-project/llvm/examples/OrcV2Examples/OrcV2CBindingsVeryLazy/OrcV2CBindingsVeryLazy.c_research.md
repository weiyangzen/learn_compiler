# Research: sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsVeryLazy/OrcV2CBindingsVeryLazy.c

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsVeryLazy/OrcV2CBindingsVeryLazy.c`
Purpose: demonstrates user-defined materialization units that synthesize module IR on demand, then pair them with lazy reexports for call-through compilation.
Important symbols/configuration: embedded `FooMod`, `BarMod`, `MainMod`; `applyDataLayout`; `Materialize` callback; `LLVMOrcCreateCustomMaterializationUnit`; `LLVMOrcMaterializationResponsibilityGetRequestedSymbols`; `LLVMOrcIRTransformLayerEmit`; lazy-reexport setup mirrors `Lazy`.
Dependencies: LLJIT, IRReader, lazy call-through/stub machinery, custom MU APIs.
Integration role: most complete C API example here for demand-driven JIT pipelines: symbol request -> custom materialization -> data layout fixup -> emit via IR layer.
Risks: `Destroy` is empty and symbol pool entries created for `FooSym`/`BarSym` and reexports are not visibly released here; `Materialize` treats any non-`1` `MainResult` as success in cleanup path; failure path manually disposes materialization responsibility only on one branch; data layout must be patched post-parse, highlighting that raw IR strings are not target-complete.
Study notes: the important conceptual split is between public lazy aliases (`foo`, `bar`) and hidden materialized implementation symbols (`foo_body`, `bar_body`).
