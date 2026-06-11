# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-annotate.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-annotate.cpp`
- Purpose: exercises C++ CodeGen for `annotate` on template member functions, fields, and globals, especially when annotation arguments include non-type template params, constexpr strings, and aggregate literals.
- Important symbols/config: `A<T,V>::test<I>` and `test2()` should emit `@llvm.global.annotations`; `B<T,V>::foo<T1,V1>::v` should emit chained `llvm.ptr.annotation` calls with synthesized `.args` constants. `RUN` uses `%clang_cc1 -emit-llvm` on x86_64 Linux and validates exact IR shapes with `FileCheck`.
- Dependencies/integration: depends on Clang lowering annotations into LLVM metadata globals and pointer-annotation intrinsics; also touches template instantiation and Itanium mangling.
- Risks: brittle against harmless IR naming/constant-packing changes, especially aggregate layout for `Struct<const T*>` and mangled symbol names. Good study point for how annotation payloads become constant metadata blobs versus runtime pointer annotations.
