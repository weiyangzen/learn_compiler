# Research: sources/llvm-project/clang/test/Sema/attr-swiftcall.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-swiftcall.c`
Purpose: semantic validation for `swiftcall`/`swiftasynccall` calling conventions and companion parameter attributes like `swift_indirect_result`, `swift_error_result`, `swift_context`, and `swift_async_context`. Important cases are incompatibility with variadics, unprototyped functions, vectorcall, parameter ordering, and pointer-type requirements; integration role is ABI-significant calling-convention checking for Swift interop.
