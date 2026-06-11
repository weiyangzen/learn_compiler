# Research: sources/llvm-project/clang/test/Index/retain-comments-from-system-headers.c

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/Index/retain-comments-from-system-headers.c`
Purpose: verify raw/brief comment retention from user code versus system-style headers, with and without `-fretain-comments-from-system-headers`, and again under modules. Key symbol is `user_function`; the included header contributes `system_function`, and `CHECK` vs `CHECK-RETAIN` compares whether system-header comments are preserved. Dependencies are the visible include name plus module map path; study note: this is a good reference for comment provenance rules and module-cache interactions.
