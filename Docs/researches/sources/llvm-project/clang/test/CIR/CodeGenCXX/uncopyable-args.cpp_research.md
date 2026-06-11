# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/uncopyable-args.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/uncopyable-args.cpp`
Purpose: ABI/call-lowering regression suite for passing C++ objects by value when copy/move constructors are deleted, defaulted, implicit, or otherwise non-trivial. Important symbols are the namespace-isolated cases (`trivial`, `move_ctor`, `all_deleted`, `definition_only`, `implicitly_deleted_copy_ctor`, etc.) and the contrast between CIR/LLVM signatures and classic codegen’s explicit byval/ptr conventions; dependencies are Itanium x86_64 C++ ABI classification, special member availability, and temporary materialization for argument passing. Integration role: proves CIR follows semantic pass-by-value rules without demanding copyability at the source level; risk/study note: these tests are mainly about ABI shape and legality of elided/direct construction, not about bodies.
