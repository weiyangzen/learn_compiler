# Research: sources/llvm-project/clang/test/CodeGen/pass-object-size.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pass-object-size.c`
Purpose: comprehensive regression suite for `pass_object_size` / `pass_dynamic_object_size` attributes, overload resolution, propagated size arguments, indirect calls, inline asm aliases, address spaces, statement expressions, and variadics. Important symbols are macros `PS`/`PDS`, `ObjectSize*`, `DynamicObjectSize*`, `NoViableOverload*`, `Indirect*`, `AsmObjectSize*`, `DifferingObjectSize*`, and `test1`..`test18`; dependencies include `__builtin_object_size`, `__builtin_dynamic_object_size`, `llvm.objectsize`, overloadable functions, and target-specific pointer address spaces. Integration role: this is a broad contract test for front-end semantic selection plus CodeGen argument synthesis; risk is very high brittleness because it locks exact call signatures and where `llvm.objectsize` should or should not appear.
