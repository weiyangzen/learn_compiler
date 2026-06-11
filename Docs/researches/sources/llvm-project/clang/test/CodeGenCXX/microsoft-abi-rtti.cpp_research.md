# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-rtti.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-rtti.cpp`
Purpose: regression test for MS C++ RTTI emission across complex inheritance graphs, especially multiple inheritance, virtual bases, access control, and duplicated base paths. Important symbols are the synthetic hierarchies (`Y/W/V/X`, `B2/A2/Z2/Y2`, `Y1/W1/V1/X1`, `C/B/A`) and the checked IR artifacts `%rtti.CompleteObjectLocator`, `%rtti.ClassHierarchyDescriptor`, `%rtti.BaseClassDescriptor`, and `%rtti.TypeDescriptor*` under both `CHECK` and `X64` prefixes. Integration role: validates Clang’s MS ABI lowering to LLVM IR for RTTI records, including x86 absolute-pointer layouts vs x64 image-base-relative fields; main risk is brittleness to mangling/layout flag changes, and the best study path is to compare how offsets/attributes differ between repeated bases, virtual bases, and x64 relative encodings.
