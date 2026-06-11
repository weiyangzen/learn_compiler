# Research: sources/llvm-project/clang/include/clang/AST/CanonicalType.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/CanonicalType.h`
Purpose: canonical-type wrapper layer (`CanQual`, `CanProxy`, `CanProxyAdaptor`) that guarantees sugar-free `QualType` handling while still exposing convenient typed accessors. Important mechanics are `CreateUnsafe`, `getAs`/`castAs`, pointer-like traits, proxy adaptors for specific type nodes, and iterator adaptors that preserve canonicality when traversing parameter types. Integration role: this is the type-system utility layer used when code wants canonical semantics enforced at the API boundary. Risks/study notes: the API is intentionally unsafe in spots (`CreateUnsafe` trusts callers), array proxy adaptors are intentionally omitted because they are not safe, and many proxy accessors deliberately return canonical wrappers instead of raw `QualType`, which changes how clients should compose operations.
