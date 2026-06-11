# Research: sources/llvm-project/clang/lib/ExtractAPI/DeclarationFragments.cpp

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/ExtractAPI/DeclarationFragments.cpp`
This is the main declaration-fragment builder for ExtractAPI: it turns AST declarations, types, templates, blocks, ObjC constructs, macros, and exception specs into structured fragment sequences with spelling, kind, and optional USR links. Important symbols are `DeclarationFragments`, `DeclarationFragmentsBuilder`, `findTypeLocForBlockDecl`, `getFragmentsForType`, `getFragmentsForTemplate{Parameters,Arguments}`, and the many per-decl builders (`getFragmentsForFunction`, `...ObjCProperty`, `...Typedef`, etc.); dependencies include Clang AST/type-loc APIs, `USRGeneration`, and `TypedefUnderlyingTypeResolver`. Risks/study notes: the file contains several visible `FIXME`s/unhandled cases, array extents may serialize evaluated values rather than original spelling, and fragment quality depends heavily on written type/source info rather than only canonical types.
