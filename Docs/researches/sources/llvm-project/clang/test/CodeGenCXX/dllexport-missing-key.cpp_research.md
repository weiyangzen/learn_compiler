# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport-missing-key.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-missing-key.cpp`
Purpose: verifies GNU-style Windows targets still export RTTI/vtable artifacts for a `dllexport` class with no out-of-line key function. `QAbstractLayoutStyleInfo` is abstract, has inline virtuals, and the test expects exported `_ZTV...` plus linkonce typeinfo/type name symbols.

Key configuration is `x86_64-windows-gnu` and `x86_64-pc-cygwin`; there is no runtime dependency beyond ABI RTTI emission. Integration role: protects Clang’s Itanium/GNU object model when Windows export rules meet “missing key function” cases. Risk/study note: this is narrowly about class metadata emission, not method bodies; a change in key-function selection or vague linkage logic would break it.
