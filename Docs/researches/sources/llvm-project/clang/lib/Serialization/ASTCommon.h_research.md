# Research: sources/llvm-project/clang/lib/Serialization/ASTCommon.h

Source group: `group-004985-3a63c5ede6f5`
Grouped report: `Docs/researches/groups/group-004985-3a63c5ede6f5_research.md`

## `sources/llvm-project/clang/lib/Serialization/ASTCommon.h`
Purpose: header for serialization utilities shared between AST reading and writing, plus lightweight inline helpers used by both sides.

Important symbols/configuration:
- `enum class DeclUpdateKind`: serialized/update event taxonomy for declaration state changes such as implicit members, definitions, instantiations, destructor resolution, mangling numbers, OpenMP markings, and export state.
- Function declarations for `TypeIdxFromBuiltin`, `ComputeHash`, `getDefinitiveDeclContext`, `isRedeclarableDeclKind`, `needsAnonymousDeclarationNumber`.
- `numberAnonymousDeclsWithin(const DeclContext *, Fn)`: template helper that iterates lexical decls, unwraps `FriendDecl` to its inner declaration, filters through `needsAnonymousDeclarationNumber`, and assigns dense indices.
- `isPartOfPerModuleInitializer(const Decl *)`: inline policy for whether eager AST consumer delivery is handled by per-module initialization, with special casing for `ImportDecl` and non-instantiated `VarDecl`.

Dependencies:
- Includes AST context/friend decl support, LLVM basics, and `ASTBitCodes.h`, tying this header directly to the serialization bitcode layer.
- Template helper depends on `DeclContext::decls()` lexical ordering.

Integration role:
- Defines shared classification APIs so AST reader and writer encode/decode declaration identity and update semantics consistently.
- `DeclUpdateKind` is a compact cross-component protocol enum; consumers must preserve ordering/meaning.

Risks:
- Changes to `DeclUpdateKind` likely affect serialized update streams; compatibility implications are high even though not shown here.
- `numberAnonymousDeclsWithin` uses lexical declaration order, so upstream ordering instability could perturb numbering.
- `isPartOfPerModuleInitializer` embeds policy in a header inline; behavior changes affect both serialization sides immediately.

Study notes:
- This header is mostly policy surface, while `ASTCommon.cpp` contains the heavy classification logic.
- The friend-unwrapping in `numberAnonymousDeclsWithin` is easy to miss but important for stable numbering semantics.
