# Research: sources/llvm-project/clang/include/clang/Driver/XRayArgs.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/XRayArgs.h`
- Purpose: parses and stores XRay instrumentation driver options and emits frontend args.
- Important symbols: `XRayArgs` holds allow/deny/attr files, extra deps, selected modes, `XRayInstrSet`, the enabling arg pointer, runtime/shared-runtime toggles, `addArgs(...)`, and queries like `needsXRayRt`, `needsXRayDSORt`, `modeList`, `instrumentationBundle`.
- Dependencies/integration: built from a `ToolChain` and arg list; used alongside sanitizer/runtime selection logic.
- Risks: runtime need is conditional on both instrumentation enablement and runtime flags; extra deps and mode lists are externally supplied strings.
- Study notes: structurally similar to `SanitizerArgs`, but much narrower in scope.
