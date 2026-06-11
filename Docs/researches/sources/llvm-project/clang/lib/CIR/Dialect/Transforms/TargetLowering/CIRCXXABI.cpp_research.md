# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/CIRCXXABI.cpp

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/CIRCXXABI.cpp`
- Purpose: provides shared, ABI-neutral helper logic for CIR C++ ABI lowering, currently only `CIRCXXABI::~CIRCXXABI`, pointer-size query, and generic array-cookie reading scaffolding.
- Important symbols/configuration: `getPtrSizeInBits()` asks `LowerModule` target info; `readArrayCookie` computes cookie start, allocation pointer, cookie alignment, and delegates size/count specifics to virtual `getArrayCookieSizeImpl` and `readArrayCookieImpl`.
- Dependencies/integration: base-class implementation used by concrete ABIs like `LowerItaniumCXXABI`; depends on `LowerModule`, `CIRBaseBuilderTy`, CIR pointer/cast/stride ops, and MLIR `DataLayout`.
- Risks/study notes: address-space handling is generic only insofar as the input pointer type carries it; the cookie contract is split between shared pointer arithmetic here and ABI-specific layout logic in subclasses.
