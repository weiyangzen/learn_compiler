# Research: sources/llvm-project/clang/test/CodeGen/attr-nomerge.cpp

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/attr-nomerge.cpp`
Purpose: validates `[[clang::nomerge]]` on calls, member operations, virtual dispatch, constructors/destructors, inline asm, traps, and builtins. Key symbols are classes `A`/`B`, `foo`, `f`, `fptr`, `g`, and the various constructor/destructor calls matched with `#[[ATTR0]]` or `#[[ATTR1]]`. Integration role is call-site anti-merge marking across many code paths; study note is that some dynamic dispatches remain unattributed while explicitly marked expressions do not.
