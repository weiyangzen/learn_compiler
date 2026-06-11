# Research: sources/llvm-project/clang/test/CIR/CodeGen/struct.c

Source group: `group-005062-2f21c1e18d50`
Grouped report: `Docs/researches/groups/group-005062-2f21c1e18d50_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/struct.c`
Purpose: tests CIR record type formation and basic struct access in C, including incomplete types, nested structs, packing/alignment, recursive and mutually recursive pointers, flexible array members, globals, locals, and member access through globals and pointers. Important symbols are the `!rec_*` metadata checks, globals like `cs`, `os`, `ps`, `pps`, `node`, `ls`, `rs`, `start`/`middle`/`end`, and functions `f` through `f6`; the core CIR operations are `cir.alloca`, `cir.get_global`, and `cir.get_member`. Dependencies are straightforward `x86_64` CIR/LLVM/OGCG runs. Integration role: it validates CIR’s type system encodings for layout-affecting attributes and forward declarations before codegen consumes them. Risk/study note: this file is especially brittle to record-layout pretty-print changes because many checks assert exact `!cir.record` spellings and nesting.
