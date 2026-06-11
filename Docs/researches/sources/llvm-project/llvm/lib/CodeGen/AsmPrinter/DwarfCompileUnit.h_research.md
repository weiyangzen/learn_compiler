# Research: sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfCompileUnit.h

Source group: `group-006271-375fc08a579b`
Grouped report: `Docs/researches/groups/group-006271-375fc08a579b_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AsmPrinter/DwarfCompileUnit.h`

- Purpose: declares `DwarfCompileUnit`, the concrete `DwarfUnit` subclass that owns compile-unit-specific DWARF state and the public API used by `DwarfDebug`/`AsmPrinter` to build CU DIEs.
- Important symbols/configuration:
  - State caches: `GlobalNames`, `GlobalTypes`, `CURanges`, `DeferredLocalDecls`, `LexicalBlockDIEs`, `AbstractLocalScopeDIEs`, `InlinedLocalScopeDIEs`, `AbstractEntities`.
  - Split-DWARF state: `Skeleton`, `DWOId`, and helper selectors `getAbstractScopeDIEs()`, `getAbstractEntities()`, `getFinalizedAbstractSubprograms()` that switch between per-CU and shared storage.
  - Implicit-pointer support cache: `ImplicitPointerDIEs`, keyed by `(DIType*, int64_t)` for artificial DIE reuse.
  - Public construction/emission API: source IDs, ranges, subprogram scopes, variable/label DIEs, call-site DIEs, imported entities, headers, addr-base, and global pubname/pubtype tracking.
  - Private lowering helpers: overload set `applyConcreteDbgVariableAttributes`, `emitImplicitPointerLocation`, `addWasmRelocBaseGlobal`, `addLocationWithExpr`.
- Dependencies: `DwarfDebug`, `DwarfUnit`, DWARF enums, lexical-scope and debug-entity machinery, LLVM ADTs, `MachineLocation`, and IR debug metadata classes.
- Integration role: this header defines the contract the rest of the asm-printer DWARF pipeline uses to populate one compile unit, including both high-level DIE creation and low-level location/range/address attachment.
- Risks:
  - The class is heavily stateful; correctness depends on consistent ordering of construction/finalization across multiple caches and scope maps.
  - Split-DWARF sharing behavior is conditional (`shareAcrossDWOCUs()`), so misuse can create subtle cross-CU ownership/look-up differences.
  - `BaseTypeRef` and implicit-pointer caches rely on later population/finalization, not immediate completeness.
- Study notes: the header cleanly exposes the feature surface that the `.cpp` implements; for reading flow, the most central entry points are `constructSubprogramScopeDIE`, `createAndAddScopeChildren`, `getOrCreateGlobalVariableDIE`, and `finishEntityDefinition`.
