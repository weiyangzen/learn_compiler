# Research: sources/llvm-project/clang/include/clang/Analysis/DomainSpecific/CocoaConventions.h

Source group: `group-004779-434924535c50`
Grouped report: `Docs/researches/groups/group-004779-434924535c50_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/DomainSpecific/CocoaConventions.h`
- Purpose: declares Cocoa/CoreFoundation naming and type-convention helpers used by Objective-C/CF-specific analyses.
- Important symbols/configuration: `ento::cocoa::isRefType`, `isCocoaObjectRef`; `ento::coreFoundation::isCFObjectRef`, `followsCreateRule`.
- Dependencies/integration/risks/study notes: thin interface over `QualType`, `FunctionDecl`, and string-prefix/name heuristics; the important integration role is ownership convention inference, especially create/copy-style APIs; risk is convention-based false positives/negatives because only declarations and names are visible here.
