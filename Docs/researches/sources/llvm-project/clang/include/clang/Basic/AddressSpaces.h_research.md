# Research: sources/llvm-project/clang/include/clang/Basic/AddressSpaces.h

Source group: `group-004780-3e9aae8d58af`
Grouped report: `Docs/researches/groups/group-004780-3e9aae8d58af_research.md`

## `sources/llvm-project/clang/include/clang/Basic/AddressSpaces.h`
- Purpose: defines Clang’s language-level address space enum and conversion helpers between AST-visible address spaces and target numeric spaces.
- Important symbols/configuration: `LangAS` enumerates OpenCL, CUDA, SYCL, pointer-size, HLSL, and Wasm spaces, with `FirstTargetAddressSpace` as the boundary; helpers include `isTargetAddressSpace`, `toTargetAddressSpace`, `getLangASFromTargetAS`, and `isPtrSizeAddressSpace`.
- Dependencies/integration: used by `QualType` address-space qualifiers and target lowering layers through `LangASMap`. Risks/study notes: enum ordering is semantically important because target address spaces are offset from `FirstTargetAddressSpace`; adding new language spaces changes that offset and must be coordinated globally.
