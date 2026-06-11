# Research: sources/llvm-project/clang/include/clang/AST/DeclID.h

Source group: `group-004767-a5af9e5e6518`
Grouped report: `Docs/researches/groups/group-004767-a5af9e5e6518_research.md`

## `sources/llvm-project/clang/include/clang/AST/DeclID.h`
Type-safe declaration-ID abstraction for serialized / deserialized ASTs, separating raw declaration IDs from local-vs-global meaning.

Important symbols:
- `PredefinedDeclIDs`: reserved low IDs for built-in AST entities such as the translation unit, Objective-C builtins, `__builtin_va_list`, `_GUID`, extern `"C"` context, builtin template entries, etc. Comments explicitly note serialization ABI significance.
- `DeclIDBase`: wraps raw `uint64_t` `DeclID` and provides comparisons, validity checks, module-file extraction, and explicit conversion to predefined IDs.
- `LocalDeclID`: ID relative to one serialized module file. Construction is mostly restricted to serializer / reader friends; supports incrementing and reader-based factory methods.
- `GlobalDeclID`: ASTContext-wide ID, encoded as `(module-file-index << 32) | local-id`; convertible to `LocalDeclID`.
- `DeclIDIterator<FromTy, ToTy>`: iterator adaptor for vectors of one ID flavor to another.
- `DenseMapInfo` specializations for `GlobalDeclID` and `LocalDeclID`.

Dependencies and integration:
- Used broadly by lazy AST references such as `LazyDeclPtr` and `ExternalASTSource::getExternalDecl`.
- Closely coupled to `ASTReader`, `ASTWriter`, and `serialization::ModuleFile`.
- Hashing and dense-map support make IDs cheap keys for deserialization tables.

Risks / sharp edges:
- The comment explicitly distinguishes local and global meanings; using the wrong type outside serialization logic would create hard-to-debug cross-module identity bugs.
- Predefined IDs are part of serialization ABI and cannot be renumbered casually.
- The 64-bit layout hardcodes module index in the upper 32 bits and local index below; any evolution has compatibility consequences.

Study notes:
- Read this as a “strong typedef layer” over raw serialized IDs.
- The important conceptual split is: `LocalDeclID` is file-relative, `GlobalDeclID` is ASTContext-relative, and low values are reserved for non-serialized builtins.
