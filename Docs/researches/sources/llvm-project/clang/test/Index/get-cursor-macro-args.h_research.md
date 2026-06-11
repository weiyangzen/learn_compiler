# Research: sources/llvm-project/clang/test/Index/get-cursor-macro-args.h

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/get-cursor-macro-args.h`
Header fixture for macro-argument cursor tests in Objective-C syntax. Important symbols are `MyClass`, nested macros `MACRO2`/`MACRO`, macro `INVOKE`, and calls `MACRO([MyClass meth])` plus `INVOKE(meth, MyClass)`. Integration role is exercising how libclang tracks macro-expanded ObjC message-send arguments; study note: nested expansion and token-origin mapping are the interesting parts here.
