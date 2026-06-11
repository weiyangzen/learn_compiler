# Research: sources/llvm-project/clang/lib/Frontend/DependencyFile.cpp

Source group: `group-004916-d5e2e5872ad4`
Grouped report: `Docs/researches/groups/group-004916-d5e2e5872ad4_research.md`

## `sources/llvm-project/clang/lib/Frontend/DependencyFile.cpp`
- Purpose: collects file/module dependencies during preprocessing/AST loading and emits make/NMake dependency files.
- Important symbols: `DependencyCollector` is the base deduplicating collector; `DependencyFileGenerator` adds output policy and final file emission; `DepCollectorPPCallbacks`, `DepCollectorMMCallbacks`, and `DepCollectorASTListener` hook preprocessor, module map, and AST reader events into the collector.
- Dependency sources handled: entered/skipped files, `#include` misses, `#embed`/`__has_embed`, `__has_include`, module map reads, module file visitation, AST input files, and extra deps pre-seeded from `DependencyOutputOptions`.
- Configuration knobs: `IncludeSystemHeaders`, `UsePhonyTargets`, `AddMissingHeaderDeps` (`-MG`-style behavior), `IncludeModuleFiles` policy (`none`/`direct`/all), output format (`Make` vs `NMake`), and `ExtraDeps`.
- Integration role: used by frontend preprocessing/module loading to accumulate dependencies in build-system-friendly order; `finishedMainFile` flushes output once preprocessing completes.
- Output behavior: `PrintFilename` implements platform-specific escaping/quoting; `outputDependencyFile` preserves discovery order, wraps long lines near 75 columns, skips `<stdin>`, and can generate phony targets for non-primary dependencies.
- Dependencies: Clang `Preprocessor`, `PPCallbacks`, `ModuleMapCallbacks`, `ASTReaderListener`, `FileManager`, and LLVM filesystem/path/raw_ostream support.
- Risks: escaping intentionally follows GCC-compatible but imperfect make behavior, especially around backslashes plus `#`; missing-header handling can suppress diagnostics and delete output file if unresolved without `-MG`; dedup is case-insensitive only on Windows, so path normalization assumptions are platform-dependent.
- Study notes: the architecture splits “when to record” from “how to emit.” Focus first on `sawDependency` policy filtering, then on callback coverage, then on final file formatting rules.
