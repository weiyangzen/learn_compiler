# Research: sources/llvm-project/llvm/lib/Target/DirectX/DXILMemIntrinsics.cpp

Source group: `group-006498-bfdf92774216`
Grouped report: `Docs/researches/groups/group-006498-bfdf92774216_research.md`

## `sources/llvm-project/llvm/lib/Target/DirectX/DXILMemIntrinsics.cpp`
- Purpose: eliminates LLVM memory intrinsics by expanding them into explicit loads/stores suitable for DXIL.
- Important symbols: `expandMemSet`, `expandMemCpy`, `expandMemMove`, `getPointeeType`, `flattenTypes`, `eliminateMemIntrinsics`.
- Dependencies: IR builders, memory intrinsic classes, DX resource pointer intrinsic typing via `dx_resource_getpointer`, `DataLayout`.
- Integration role: removes `memcpy/memset/memmove` intrinsics before final backend stages that expect explicit memory operations.
- Behavior details: `memset` only handles array allocas with constant size; `memcpy` flattens array/struct layouts and copies leaf objects by byte offset; `memmove` is unimplemented and immediately fatal.
- Risks/study notes: code is assert-heavy and assumes constant lengths/non-volatile patterns; pointer-type inference is complex but local, especially for `i8` GEP/ptradd cases.
