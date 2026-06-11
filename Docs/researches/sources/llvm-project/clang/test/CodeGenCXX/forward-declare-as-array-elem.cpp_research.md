# Research: sources/llvm-project/clang/test/CodeGenCXX/forward-declare-as-array-elem.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/forward-declare-as-array-elem.cpp`
- Purpose: verifies correct layout/codegen when an array of forward-declared type is referenced before the definition is seen.
- Important symbols/config: `struct S; extern S a[10]; S(*b)[10] = &a; struct S { int x; }; int f() { return a[3].x; }`; `CHECK` expects offset `12`, proving element size is taken from final `S`, not a placeholder byte type.
- Dependencies/integration: emitted LLVM IR for Linux x86_64; protects Clang’s deferred layout handling for incomplete array element types.
- Risks/study notes: this is ABI-sensitive; wrong element-size computation would silently misaddress globals.
