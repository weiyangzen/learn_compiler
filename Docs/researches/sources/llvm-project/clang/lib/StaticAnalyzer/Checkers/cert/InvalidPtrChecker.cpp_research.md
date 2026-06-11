# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/cert/InvalidPtrChecker.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/cert/InvalidPtrChecker.cpp`
- Purpose: CERT checker for use of pointers invalidated by environment-modifying functions or by APIs whose previous returned buffer becomes invalid after a subsequent call.
- Important symbols: `InvalidPtrChecker`, state traits `InvalidMemoryRegions`, `MainEnvPtrRegion`, `GetenvEnvPtrRegions`, `PreviousCallResultMap`; handler maps `EnvpInvalidatingFunctions` and `PreviousCallInvalidatingFunctions`; `findInvalidatedSymbolicBase`.
- Dependencies: path-sensitive callbacks `Location`, `BeginFunction`, `PostCall`; `CallDescriptionMap`; note tags and bug reports.
- Integration role: seeds `main`’s `envp`, tracks `getenv` results, invalidates them after functions like `setenv`/`putenv`, and also tracks “previous return buffer invalidated by next call” APIs such as `strerror` and `setlocale`.
- Risks: invalidation tracking is region/symbolic-base based and intentionally conservative; optional pedantic mode `InvalidatingGetEnv` changes semantics; only non-inlined calls are checked for invalidated-argument usage.
- Study notes: diagnostics use note tags to highlight the last invalidation point and avoid duplicate earlier notes by clearing prior interestingness markers.
