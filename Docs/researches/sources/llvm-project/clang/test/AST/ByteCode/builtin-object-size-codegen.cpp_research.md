# Research: sources/llvm-project/clang/test/AST/ByteCode/builtin-object-size-codegen.cpp

Source group: `group-005011-5e3a9dc05bfb`
Grouped report: `Docs/researches/groups/group-005011-5e3a9dc05bfb_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/builtin-object-size-codegen.cpp`
- Purpose: C++ IR codegen coverage for `__builtin_object_size` across inheritance, arrays, flexible zero-length members, globals, and by-value parameters.
- Important symbols/configuration: local and global `A/B/C` hierarchies, multiple `gi = __builtin_object_size(...)` cases using modes `0..3`, zero-length `double c[0]`, and casts through base pointers.
- Dependencies/integration: `FileCheck` against LLVM IR objectsize intrinsic calls and constant stores; dual-run with old/new interpreter flags but the assertions are codegen-oriented.
- Risks/study notes: layout-sensitive due to inheritance offsets and subobject boundaries. Distinguishes when frontend can fold to a constant (`store i32 16/8/4`) vs when it must call `llvm.objectsize`.
