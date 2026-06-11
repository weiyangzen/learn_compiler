# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/COFFVCRuntimeSupport.h

Source group: `group-006191-62c55a52dfc3`
Grouped report: `Docs/researches/groups/group-006191-62c55a52dfc3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/COFFVCRuntimeSupport.h`
Provides `COFFVCRuntimeBootstrapper`, responsible for locating MSVC/UCRT libraries, loading either static or dynamic VC runtime symbol definitions into a `JITDylib`, and optionally running static-runtime initialization. Dependencies are ORC core/object-linking/EPC headers plus platform path discovery helpers hidden in the implementation; integration-wise it is a COFFPlatform helper for making JIT’d Windows code compatible with the CRT. Study risks: the API surface exposes many build-mode distinctions (static vs dynamic, debug vs release, library-set differences), so misconfiguration is easy and correctness depends on matching the runtime flavor used when the object files were produced.
