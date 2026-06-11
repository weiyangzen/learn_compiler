# Research: sources/llvm-project/clang/include/clang/AST/DeclFriend.h

Source group: `group-004767-a5af9e5e6518`
Grouped report: `Docs/researches/groups/group-004767-a5af9e5e6518_research.md`

## `sources/llvm-project/clang/include/clang/AST/DeclFriend.h`
Dedicated AST model for C++ `friend` declarations plus `CXXRecordDecl` friend iteration helpers.

Important symbols:
- `FriendDecl`: final `Decl` representing either a friend declaration (`NamedDecl*`) or friend type (`TypeSourceInfo*`) via `FriendUnion`.
- Stores:
  - `NextFriend` as a lazily-loaded singly linked list node within a class.
  - `FriendLoc`, optional `EllipsisLoc` for pack expansions.
  - `UnsupportedFriend` flag for currently ignored/underimplemented forms.
  - trailing `TemplateParameterList*` array for outer template parameter lists on certain friend type forms.
- Core queries: `getFriendType`, `getFriendDecl`, `getFriendTypeNumTemplateParameterLists`, `isPackExpansion`, `isUnsupportedFriend`, and `getSourceRange`.
- `CXXRecordDecl::friend_iterator`, `friend_begin/end`, `friends`, `pushFriendDecl` provide class-local traversal over the reverse-built friend chain.

Dependencies and integration:
- Depends on `DeclCXX.h` because friend ownership and iteration are attached to `CXXRecordDecl`.
- Includes `DeclTemplate.h`, `ExternalASTSource.h`, `TypeLoc.h`; source-range logic distinguishes `FunctionDecl`, `FunctionTemplateDecl`, `ClassTemplateDecl`, and `DeclaratorDecl`.
- Serialization/import hooks are first-class via `ASTDeclReader/Writer` and `ASTNodeImporter`.

Risks / sharp edges:
- Friend list order is reverse insertion order (`pushFriendDecl` prepends). Consumers needing source order must not assume iteration order matches lexical order.
- `UnsupportedFriend` is effectively an authorization escape hatch; semantic code must treat it carefully because it means “accepted but not modeled fully”.
- `getSourceRange` is heterogeneous and branches by stored friend kind, so edge cases around templated / elaborated friend types are easy to mishandle.

Study notes:
- The key design is that a friend is attached semantically to the declaring class, not necessarily to the namespace where its named declaration lives.
- When reading class friendship handling elsewhere, remember that the class stores a linked list of `FriendDecl`, not direct `NamedDecl` references only.
