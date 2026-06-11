# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-in-c-struct.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-in-c-struct.c`
Purpose: extensive test for `__ptrauth`-qualified pointers inside C structs, including copy/move constructors/assignments synthesized for address-discriminated members, by-value passing, return, arrays, nested structs, and blocks/byref captures. Important symbols are macros `AQ1_50`, `AQ2_30`, `IQ`, structs `SA`, `SA2`, `SI`, nested wrappers, `getSA`, `calleeSA`, `g0`, and many `test_*` functions; dependencies include Blocks, helper thunks like `__copy_constructor_*`, and ptrauth blend/resign/auth intrinsics. Integration role: this is the structural-data counterpart to function-pointer tests, proving that aggregates carrying signed pointers are copied and moved with re-signing rather than raw memcpy where needed; risk is extremely high due to generated helper naming and slot-sensitive discrimination.
