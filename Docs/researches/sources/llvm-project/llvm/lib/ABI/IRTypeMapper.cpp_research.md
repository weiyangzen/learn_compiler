# Research: sources/llvm-project/llvm/lib/ABI/IRTypeMapper.cpp

Source group: `group-006249-48c7769b0371`
Grouped report: `Docs/researches/groups/group-006249-48c7769b0371_research.md`

## `sources/llvm-project/llvm/lib/ABI/IRTypeMapper.cpp`
`IRTypeMapper` converts ABI model types (`llvm::abi::Type` hierarchy) into concrete LLVM IR `Type*`, memoizing by source type pointer. Important paths are `convertType`, per-kind helpers for arrays/vectors/records/complex/member-pointers, and `createStructFromFields`, which materializes explicit padding and union layouts. Dependencies include ABI type definitions, `DataLayout`, `DerivedTypes`, `APFloat`, and LLVM container utilities; integration role is lowering ABI descriptions into IR types suitable for codegen or ABI reasoning. Risks/study notes: bitfields are asserted away before IR mapping, sub-byte padding is unsupported, union lowering chooses the largest field plus tail padding, and correctness depends on ABI `FieldInfo` offsets/sizes already being normalized.
