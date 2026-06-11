# Research: sources/llvm-project/clang/lib/Analysis/CocoaConventions.cpp

Source group: `group-004845-9ffad46dea06`
Grouped report: `Docs/researches/groups/group-004845-9ffad46dea06_research.md`

## `sources/llvm-project/clang/lib/Analysis/CocoaConventions.cpp`
- Purpose: implements Cocoa/CoreFoundation naming/type heuristics used by analyses that reason about ownership and reference-counted object conventions.
- Important symbols: `cocoa::isRefType()` recognizes CF-style opaque pointer typedef stacks ending in `Ref`; `coreFoundation::isCFObjectRef()` extends that to CF/CG/CM/DiskArbitration families; `cocoa::isCocoaObjectRef()` recognizes Objective-C object pointer types and NSObject-derived interfaces; `coreFoundation::followsCreateRule()` scans function names for `Create`/`Copy` ownership conventions.
- Dependencies and integration: depends on AST `QualType`, Objective-C decls, identifier access, and `CharInfo` helpers; consumed by higher-level ownership/retain-release analyses, not implemented here.
- Behavioral details: typedef-unwrapping explicitly rejects `xpc_` names even if they look CF-like; forward-declared Objective-C interfaces are assumed NSObject-like; create-rule matching is lexical and case-sensitive in ways designed to avoid matching substrings inside other words.
- Risks: heuristics are intentionally convention-based, so framework-specific edge cases can slip through; `isRefType()` assumes a `void *` style underlying representation; `followsCreateRule()` ignores annotations or semantics beyond the name.
- Study notes: this file is small but foundational; most value comes from understanding what ownership analyses treat as “object-like” without requiring full semantic modeling.
