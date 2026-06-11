# Research: sources/llvm-project/clang/test/CodeGenCXX/dllimport-template-sdm.cpp

Source group: `group-005785-02c364f6ea16`
Grouped report: `Docs/researches/groups/group-005785-02c364f6ea16_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-template-sdm.cpp`
Purpose: regression for PR37232 about propagation of DLL attributes from derived/exported-imported classes to static data members of template specializations. It shows that propagated `dllimport` affects template methods but not base template static data members, while propagated `dllexport` does apply to those static members.

Important symbols are `A<T>::csdm`, `A<T>::sdm`, `Exporter`, `B<T>`, and `C<T>`, with `DLLATTR` switching between import/export modes. Dependencies are MSVC codegen for constexpr/static data member instantiation and attribute propagation through inheritance and forward declarations. Integration role: captures a nuanced policy distinction between methods and static data members for template specializations. Risk/study note: the comments explicitly document intended asymmetry; “fixing” it uniformly would break expected behavior.
