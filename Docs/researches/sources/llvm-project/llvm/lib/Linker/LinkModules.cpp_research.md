# Research: sources/llvm-project/llvm/lib/Linker/LinkModules.cpp

Source group: `group-006355-e139db909a4f`
Grouped report: `Docs/researches/groups/group-006355-e139db909a4f_research.md`

## `sources/llvm-project/llvm/lib/Linker/LinkModules.cpp`
Purpose: implements the higher-level module linker policy on top of `IRMover`, including symbol-resolution rules, COMDAT selection, lazy linking, and optional post-link internalization callbacks.

Important symbols/configuration:
- `ModuleLinker` drives the process with `ValuesToLink`, link `Flags`, `Internalize` set, and `InternalizeCallback`.
- `shouldLinkFromSource` encodes resolution policy across declarations, common/linkonce/weak/external cases.
- COMDAT handling is explicit through `computeResultingSelectionKind`, `getComdatResult`, `ReplacedDstComdats`, and `NonPrevailingComdats`.
- `addLazyFor` lazily pulls additional globals, especially COMDAT peers, and populates `Internalize`.
- Public APIs are `Linker::linkInModule`, static `Linker::linkModules`, and C API `LLVMLinkModules2`.

Dependencies:
- Uses `IRMover`, `Comdat`, `SetVector`, `StringSet`, and diagnostics via `LinkDiagnosticInfo`.

Integration role:
- This layer decides what should be linked before delegating the actual cloning/remapping to `IRMover`.
- It is the user-facing IR-module linker entrypoint used by C++ and C APIs.

Risks:
- COMDAT replacement is subtle, especially `Largest`, `ExactMatch`, `SameSize`, and `NoDeduplicate`.
- Some non-prevailing COMDAT members are rewritten to `AvailableExternallyLinkage` or cloned into private vars; this is correctness-sensitive.
- Errors are still surfaced as diagnostics plus `bool` status rather than structured `Error` to callers.

Study notes:
- Read `run()` for the overall flow: choose COMDAT winners, drop/adjust replaced defs, collect `ValuesToLink`, then call `Mover.move()`.
- `LinkOnlyNeeded` and `OverrideFromSrc` heavily change behavior; they are the main policy flags to keep in mind.
