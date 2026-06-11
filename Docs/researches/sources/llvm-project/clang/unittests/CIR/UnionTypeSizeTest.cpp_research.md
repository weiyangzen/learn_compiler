# Research: sources/llvm-project/clang/unittests/CIR/UnionTypeSizeTest.cpp

Source group: `group-006115-76845136860c`
Grouped report: `Docs/researches/groups/group-006115-76845136860c_research.md`

## `sources/llvm-project/clang/unittests/CIR/UnionTypeSizeTest.cpp`
- Purpose: regression tests that CIR union `RecordType` reports size in bits correctly through MLIR `DataLayout`.
- Important symbols: `RecordType::get(..., Union)`, `complete`, `mlir::DataLayout::getTypeSizeInBits`.
- Dependencies/integration: ties CIR type implementation into MLIR data-layout queries; covers single-member, multi-member, and empty unions.
- Risks/study notes: explicitly guards “bits not bytes”; layout behavior for unions is ABI-relevant, so this is a useful fast regression test.
