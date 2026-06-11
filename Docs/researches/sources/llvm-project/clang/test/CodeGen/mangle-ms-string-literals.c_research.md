# Research: sources/llvm-project/clang/test/CodeGen/mangle-ms-string-literals.c

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/mangle-ms-string-literals.c`
Purpose: verifies MSVC mangling of string literals used in aggregate initialization when the literal is truncated or padded in C. `crbug857442` creates two local structs, one with `char s[2] = "hello"` and one with `char s[16] = "hello"`, and FileCheck matches the emitted literal symbol names. Integration role: this covers constant-data naming rather than function mangling. Risk: it is sensitive to exact literal encoding rules and to the C-only truncation allowance called out in the comment.
