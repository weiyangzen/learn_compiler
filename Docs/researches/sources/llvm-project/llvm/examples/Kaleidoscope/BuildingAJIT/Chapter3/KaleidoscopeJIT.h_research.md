# Research: sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter3/KaleidoscopeJIT.h

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/BuildingAJIT/Chapter3/KaleidoscopeJIT.h`
Extends the JIT wrapper to lazy compilation using `EPCIndirectionUtils`, `IRPartitionLayer`, and `CompileOnDemandLayer`. Important state includes `EPCIU`, executor-provided `MemMgr`/`MemAccess`, `IPLayer`, `CODLayer`, and the lazy-call-through error trampoline `handleLazyCallThroughError`; `addModule` now routes through `CODLayer.add`. Dependencies expand to ORC lazy-call machinery and in-process reentry setup via `setUpInProcessLCTMReentryViaEPCIU`. Integration role: enables symbols to exist before bodies are compiled, with first call triggering materialization. Risks/study notes: teardown now must clean both `ExecutionSession` and `EPCIU`; lazy infrastructure increases failure modes around missing bodies and platform/executor setup.
