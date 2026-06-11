# Research: sources/llvm-project/clang/include/clang/AST/AttrVisitor.h

Source group: `group-004763-300ff5a1ead8`
Grouped report: `Docs/researches/groups/group-004763-300ff5a1ead8_research.md`

## `sources/llvm-project/clang/include/clang/AST/AttrVisitor.h`
Purpose: generic visitor scaffold for attribute subclasses, with generated dispatch from `attr::Kind` to `Visit<Name>Attr`. It provides both mutable and const-preserving flavors via `AttrVisitor` and `ConstAttrVisitor`. Integration role: many AST consumers need type-directed behavior over the generated attribute class family, and this centralizes the dispatch pattern. Risks/study notes: default per-attribute handlers fall back to `VisitAttr`, so missing overrides degrade gracefully; the switch depends on `AttrList.inc`, making TableGen output part of the ABI of this visitor interface.
