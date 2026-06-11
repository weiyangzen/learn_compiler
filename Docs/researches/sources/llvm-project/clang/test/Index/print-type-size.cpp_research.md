# Research: sources/llvm-project/clang/test/Index/print-type-size.cpp

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/print-type-size.cpp`
Purpose: large regression suite for libclang size/alignment/offset reporting across C++ records, inheritance, anonymous aggregates, incomplete types, packed attributes, VLAs, templates, and crash-prone invalid code. It compares 64-bit Linux against 32-bit Darwin layouts.

Important symbols/configuration: namespaces `basic`, `Incomplete`, `Sizes`, `Test1`, `Test2`, `Test3`, `NotConstantSize`, `CrashTest`; many classes/structs/unions with inheritance and bit-fields; target-specific `CHECK64`/`CHECK32`. Dependencies are Clang AST record layout, target ABI rules, invalid/incomplete type recovery, and libclang size-query APIs. Risk is high: this is an ABI-heavy golden test with many line-sensitive layout expectations.

Study notes: several checks intentionally cover invalid or incomplete constructs with sentinel values like `offsetof=-1/0`, `sizeof=-4`, or missing definitions, so the regression surface includes crash resistance as much as correct layout.
