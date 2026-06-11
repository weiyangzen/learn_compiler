# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckObjCDealloc.cpp

Source group: `group-004990-3274520ac26e`
Grouped report: `Docs/researches/groups/group-004990-3274520ac26e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/CheckObjCDealloc.cpp`
- Purpose: Objective-C manual-retain-release checker for `-dealloc`, focused on synthesized property-backed ivars. It warns about missing releases, extra releases, and calling `-dealloc` directly on retained ivars.
- Important symbols/config: `ReleaseRequirement` classifies ivars as `MustRelease`, `MustNotReleaseDirectly`, or `Unknown`. `REGISTER_MAP_WITH_PROGRAMSTATE(UnreleasedIvarMap, SymbolRef, SymbolSet)` tracks, per object instance symbol, which ivar-loaded symbols still require release.
- Dependencies: heavy ObjC AST/analyzer integration: property implementation declarations, selector/identifier interning, message/call hooks, `eval::Assume`, pointer-escape handling, and target/platform checks. Registration is gated off under GC-only or ARC.
- Integration role: mixes AST validation (`checkASTDecl` for missing `-dealloc`) with path-sensitive tracking inside deallocation bodies and callees. It accounts for direct `release`, property-nilling, `_Block_release`, assumptions to nil, and conservative escape removal.
- Risks: intentionally specialized to synthesized retainable properties under MRR. Behavior includes framework-specific exceptions (`NSObject`, `SenTestCase`/`XCTestCase`, `CIFilter`, nib-loaded outlets on macOS), so portability of conclusions is limited. The checker reasons from loaded symbols, so unusual storage/update patterns may evade tracking.
- Study notes: the main mental model is “start `-dealloc` with a set of ivar values that must be released; remove items as evidence appears; report leftovers before/at `[super dealloc]` or function exit.” `diagnoseExtraRelease` and `diagnoseMistakenDealloc` are separate from the tracked-set mechanism.
