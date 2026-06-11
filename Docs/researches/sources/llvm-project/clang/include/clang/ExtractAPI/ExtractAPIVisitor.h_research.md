# Research: sources/llvm-project/clang/include/clang/ExtractAPI/ExtractAPIVisitor.h

Source group: `group-004801-f2a51d5cbbeb`
Grouped report: `Docs/researches/groups/group-004801-f2a51d5cbbeb_research.md`

## `sources/llvm-project/clang/include/clang/ExtractAPI/ExtractAPIVisitor.h`
Purpose: main AST-to-`APISet` collector. It uses `RecursiveASTVisitor` to walk Clang declarations and emits typed `APIRecord`s with declaration fragments, comments, hierarchy, and relationship metadata.

Important symbols/configuration:
- `impl::ExtractAPIVisitorBase<Derived>` contains most logic; public `ExtractAPIVisitor<>` supplies permissive defaults.
- Visit/walkup methods cover global vars/functions, enums, namespaces, records, C++ methods/templates/specializations, Objective-C containers/members, concepts, and typedefs.
- Filtering hooks: `shouldDeclBeIncluded(const Decl*)` and `fetchRawCommentForDecl(const Decl*)`.
- Helpers derive symbol hierarchy (`createHierarchyInformationForDecl`), module provenance (`getOwningModuleName`), base classes (`getBases`), anonymous-tag handling (`maybeMergeWithAnonymousTag`), and typedef naming for anonymous tags.

Dependencies:
- Heavy use of Clang AST, parent maps, module info, USR generation, availability, declaration-fragment builders, and `TypedefUnderlyingTypeResolver`.

Integration role:
- Populates `APISet` as the extraction phase between parsing and serialization.
- Encodes many policy choices: which declarations are skipped, how anonymous/embedded tags are represented, how properties/methods map to records, and how parent-child record chains are formed.

Risks:
- A lot of behavior is policy embedded in traversal code, especially skips for templates, locals, embedded declarations, and implicit methods.
- Anonymous-tag merging/removal is subtle: records may be created then removed or have child chains stolen into enclosing vars/fields/typedef-like representations.
- Parent hierarchy is USR-based and depends on previously created records; ordering assumptions matter.
- Some collection logic is asymmetrical: e.g. `recordObjCProperties` tracks `readonly` but the `Dynamic` bit is defined in `ObjCPropertyRecord` and not set here.

Study notes:
- This file is the best place to understand ExtractAPI semantics.
- The default `fetchRawCommentForDecl` falls back from embedded declarators to underlying tag comments, which explains how anonymous-tag typedef docs survive.
