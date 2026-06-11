# Research: sources/llvm-project/clang/test/CodeGenCXX/ms-inline-asm-fields.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ms-inline-asm-fields.cpp`
Purpose: tests MS-style inline asm field/member addressing, including nested fields, namespace globals, templates, and named asm functions. Important symbols are `A`, `asdf::a_global`, `msvc_dcas_x86<Signed>::store`, and the `"PR26001"` asm label. Dependencies/integration: x86-only asm-block parsing and IR constraint generation. Risks/study notes: study the generated GEP chains before the asm call; that is the actual semantic content being pinned.
