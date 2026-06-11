# Research: sources/llvm-project/clang/test/ExtractAPI/global_func_template.cpp

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/ExtractAPI/global_func_template.cpp`
Covers global function templates with both `void` and dependent return types. It checks function template display names, precise IDs (`c:@FT@...`), parameter fragment serialization, and `swiftGenerics` emission for `Foo` and `Fizz`; run path is normalized JSON diff. Study note: dependent types appear as `c:t0.0`, which is the key ABI-ish encoding to recognize in template symbol graphs.
