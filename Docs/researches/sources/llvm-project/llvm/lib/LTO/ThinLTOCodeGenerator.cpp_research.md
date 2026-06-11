# Research: sources/llvm-project/llvm/lib/LTO/ThinLTOCodeGenerator.cpp

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/LTO/ThinLTOCodeGenerator.cpp`
Purpose: legacy ThinLTO backend driver for the old LTO API. It builds the combined summary index, computes preservation/import/export decisions, runs per-module promotion/internalization/import/optimization/codegen, and optionally caches outputs.

Important symbols/configuration:
- `saveTempBitcode`, `loadModuleFromInput`, `verifyLoadedModule`, `crossImportIntoModule`, `optimizeModule`, `codegenModule` are the core stage helpers.
- `ModuleCacheEntry` wraps cache-key construction, cache load, and cache write using `computeLTOCacheKey` and `writeToOutput`.
- `ProcessThinLTOModule` is the per-module pipeline: promote, finalize/internalize, import, type-test update, optimize, then either emit bitcode or object code.
- Global CLI opts drive behavior: `ThreadCount`, remarks flags, `LTORunCSIRInstr`, `LTOCSIRProfile`, `SampleProfileFile`, `LTODiscardValueNames`.
- `ThinLTOCodeGenerator::run()` splits work into sequential thin-link/index analysis and parallel backend execution.

Dependencies:
- Uses LLVM summaries/import infrastructure (`ModuleSummaryIndex`, `FunctionImporter`, `ComputeCrossModuleImport`, `thinLTO*` helpers, WPD/devirt helpers).
- Uses `PassBuilder` and new PM for the ThinLTO optimization pipeline, but `legacy::PassManager` for final machine code emission.
- Depends on `lto::InputFile`, `TargetMachineBuilder`, `ThreadPool`, cache pruning, optimization remarks, and object/bitcode readers/writers.

Integration role:
- This is the main bridge between linker-provided bitcode inputs and final ThinLTO object files or in-memory buffers.
- It also exposes smaller legacy API operations such as `promote`, `crossModuleImport`, `internalize`, `optimize`, `emitImports`, and `gatherImportedSummariesForModule`.

Risks:
- Several paths still note missing linker information (`FIXME` around `ClearDSOLocalOnDeclarations`, WPD visibility, dynamic exports), so behavior is conservative.
- `report_fatal_error` is used widely; many failures are process-fatal instead of recoverable.
- Cache correctness depends on summary hashes and resolution state; stale or missing module hashes disable caching entirely.
- Concurrent backend lambdas capture shared state; code explicitly pre-seeds maps to make threaded access safe, so changes here are concurrency-sensitive.

Study notes:
- Read `run()` first; most helper functions exist to support its two-phase model.
- Pay attention to the distinction between summary/index mutations done before backend launch and module IR mutations done inside `ProcessThinLTOModule`.
- The preserved-symbol flow is GUID-based, not name-based, after conversion from input-file symbol tables.
