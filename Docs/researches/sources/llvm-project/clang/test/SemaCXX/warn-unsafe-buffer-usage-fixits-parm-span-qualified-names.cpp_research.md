# Research: sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-span-qualified-names.cpp

Source group: `group-006084-f5455fd44930`
Grouped report: `Docs/researches/groups/group-006084-f5455fd44930_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-unsafe-buffer-usage-fixits-parm-span-qualified-names.cpp`
Purpose: checks parameter fix-it generation for out-of-line definitions with qualified names and nested namespaces. It also covers typedef-qualified pointee types (`NS1::MyType`). Integration role is source reconstruction when the function spelling includes namespace qualification and declarations are split from definitions. Study note: emitted wrapper bodies preserve the fully qualified callee name.
