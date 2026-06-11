# Research: sources/llvm-project/clang/test/Sema/attr-c2x.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-c2x.c`
Purpose: smoke tests C2x attribute syntax in C for several Clang/GNU attributes, including address spaces, enum attrs, overloadable, Swift calling-convention/context attrs, ownership attrs, unavailable messages, `nodiscard`, and GCC namespace spellings. Important symbols are `Foo`, `EnumOpen`, `EnumFlag`, overloaded `foo`, Swift-context declarations, `f1/f2`, `foo2/bar`, and `ctor_func`/`hot_func*`. Dependencies are C2x mode and mixed standard/vendor attribute parsing. Integration role: parser-and-Sema coverage for modern attribute syntax in C. Risks/study notes: unsupported GCC attrs (`abi_tag`, `init_priority`) must warn-and-ignore rather than fail.
