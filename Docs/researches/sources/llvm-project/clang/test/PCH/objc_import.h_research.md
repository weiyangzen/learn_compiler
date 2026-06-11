# Research: sources/llvm-project/clang/test/PCH/objc_import.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/objc_import.h`
Helper header for import tests defining `TestPCH`, forward declarations, and `@compatibility_alias` use. `OldID1` is only aliased/forward-declared, while `OldID2` also gets an interface with `-meth`, so the consumer can test alias import behavior under different completeness states. Risk is alias or forward-decl identity drift after PCH load.
