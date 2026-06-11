# Research: sources/llvm-project/clang/include/clang/Sema/ObjCMethodList.h

Source group: `group-004809-683868b96596`
Grouped report: `Docs/researches/groups/group-004809-683868b96596_research.md`

## `sources/llvm-project/clang/include/clang/Sema/ObjCMethodList.h`
- Purpose: compact linked-list node for Objective-C method overload buckets keyed by selector.
- Important symbols: `ObjCMethodList` stores an `ObjCMethodDecl*` plus a one-bit “has more than one decl with this signature” flag, and a `Next` pointer plus two extra bits using `PointerIntPair`.
- Dependencies/configuration: depends only on ObjC decl definitions and LLVM pointer tagging.
- Integration role: likely used in global/method-pool lookup structures where multiple methods share a selector but differ in signature or provenance.
- Risks: comment explicitly warns that added fields must be serialized, so layout stability matters. The meaning of `NextAndExtraBits`’s two bits is not described here; consumers must interpret them consistently elsewhere.
- Study notes: this is intentionally tiny and copyable; the real semantics live in the containers that chain these nodes together.
