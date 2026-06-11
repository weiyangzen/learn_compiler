# Research: sources/llvm-project/clang/test/Layout/ms-x86-bitfields-vbases.cpp

Source group: `group-005834-5153642fa30e`
Grouped report: `Docs/researches/groups/group-005834-5153642fa30e_research.md`

## `sources/llvm-project/clang/test/Layout/ms-x86-bitfields-vbases.cpp`
Purpose: checks placement of bit-fields in classes with virtual bases on x86 and x64 MS layout. Key cases are `A`..`E`, varying bit-field base type (`char`, `short`, `long long`), zero-width separators, trailing ordinary members, and multiple virtual bases; all expected dumps focus on where the bit-field begins relative to the vbtable pointer and where virtual bases start. Integration role: this targets the interaction between bit-field storage and the nonvirtual prefix of MS-inheritance objects; risk is off-by-one-byte packing around vbptrs and zero-width reset behavior.
