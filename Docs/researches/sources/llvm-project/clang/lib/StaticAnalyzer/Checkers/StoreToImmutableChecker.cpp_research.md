# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StoreToImmutableChecker.cpp

Source group: `group-004997-c47f0627832e`
Grouped report: `Docs/researches/groups/group-004997-c47f0627832e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/StoreToImmutableChecker.cpp`
- Purpose: report writes into immutable memory, covering global read-only storage and effectively `const` regions; the header comment ties this to CERT ENV30-C.
- Core symbols:
  - `StoreToImmutableChecker : Checker<check::Bind>` hooks assignment/bind events.
  - `isEffectivelyConstRegion` classifies immutable targets:
    - `GlobalImmutableSpaceRegion`,
    - `TypedRegion` with const-qualified location/pointee type,
    - `SymbolicRegion` with const-qualified pointee static type.
  - `getInnermostConstRegion` walks super-regions to find enclosing immutable storage.
  - `getInnermostEnclosingConstDeclRegion` finds a const-qualified declaration to anchor a note.
- Main behavior:
  - `checkBind` ignores non-region stores and declaration initializers (`AtDeclInit`).
  - If the target is in immutable global storage or under a const region, it emits a non-fatal bug report.
  - The report highlights the source range and, when possible, adds a note at the const declaration site.
- Visible dependencies:
  - Static Analyzer memory-region model (`MemRegion`, `TypedRegion`, `SymbolicRegion`, `DeclRegion`, `SubRegion`).
  - Bug reporting and checker registration infrastructure.
- Integration role:
  - A focused memory-safety/style checker that relies on existing region typing rather than modeling specific APIs.
- Risks and limits visible in code:
  - Explicitly does not cover `AllocaRegion`; stack-allocated untyped memory is excluded by design.
  - Const detection is type/region based, so precision depends on earlier region typing and desugaring.
  - It suppresses declaration initialization writes, which avoids false positives but also means initialization-time misuse is out of scope here.
- Study notes:
  - The checker is simple but heavily dependent on region hierarchy traversal.
  - Distinguish “global immutable space” from “const-qualified declared object”: the former changes the main warning text, the latter mainly drives note emission.
