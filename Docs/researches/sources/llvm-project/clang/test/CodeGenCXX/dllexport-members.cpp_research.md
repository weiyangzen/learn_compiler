# Research: sources/llvm-project/clang/test/CodeGenCXX/dllexport-members.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-members.cpp`
Purpose: exhaustive CodeGen coverage for `__declspec(dllexport)` on C++ members under MSVC, MinGW, and Cygwin ABIs. It checks normal/virtual/static/protected/private members, nested classes, static data members, special members, allocation functions, member function templates, member variable templates, and class-template member specializations, with `FileCheck` asserting linkage (`dso_local`, `weak_odr`, `linkonce_odr`), calling convention, mangling, COMDAT use, and whether export propagates or not.

Important symbols are `ExportMembers`, `ExportMembers::Nested`, `ExportSpecials`, `ExportInlineSpecials`, `ExportDefaultedDefs`, `ExportDefaultedInclassDefs`, `ExportAlloc`, `MemFunTmpl`, `MemVarTmpl`, and `ClassTmplMem<int>`. Dependencies are limited to Clang cc1 flags, ABI-specific mangling, and `malloc/free` for allocation tests. Integration role: regression net for Clang’s Windows DLL attribute lowering on member declarations/definitions and template instantiation paths. Risks/study notes: many checks encode ABI/version-specific behavior, especially MSVC 2013 vs 2015 defaulted in-class members and the fact that explicit specializations only export when explicitly annotated.
