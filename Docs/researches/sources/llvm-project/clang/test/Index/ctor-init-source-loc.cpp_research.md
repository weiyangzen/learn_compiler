# Research: sources/llvm-project/clang/test/Index/ctor-init-source-loc.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/ctor-init-source-loc.cpp`
Purpose: checks source-location attribution for references appearing in constructor initializer types across dependent names, nested templates, namespaces, and typedef-like member chains. This is a precise cursor/source-range test for `TypeRef`, `TemplateRef`, and `NamespaceRef` extents in complex dependent initializer syntax.
