# Research: sources/llvm-project/clang/test/SemaCXX/ptrauth-type-discriminator.cpp

Source group: `group-006076-001b9188e3a2`
Grouped report: `Docs/researches/groups/group-006076-001b9188e3a2_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ptrauth-type-discriminator.cpp`
Validates `__builtin_ptrauth_type_discriminator` and its relation to mangled-name string discriminators for member-function and function types. Important symbols are `dependentOperandDisc<T>()`, `S::foo`, and discriminator constants `d0`–`d5`, plus negative calls on values, arrays, and pointer types. Integration role is constexpr builtin evaluation and target gating for pointer authentication; risk lies in hardcoded numeric discriminator values, which are precise but brittle if encoding rules change.
