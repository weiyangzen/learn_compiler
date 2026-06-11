# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/LowerItaniumCXXABI.cpp

Source group: `group-004869-351d0234c790`
Grouped report: `Docs/researches/groups/group-004869-351d0234c790_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/TargetLowering/LowerItaniumCXXABI.cpp`
- Purpose: concrete `CIRCXXABI` implementation for Itanium-family ABIs, including ARM/AArch64 variations, covering member pointers, dynamic casts, vtable queries, and array cookies.
- Important symbols/configuration: `LowerItaniumCXXABI` stores `useARMMethodPtrABI` and `use32BitVTableOffsetABI`; key methods lower data/member pointer representations, constants, runtime member access, method dispatch via vtable or direct function pointer, base/derived adjustments, comparisons, bool casts, `dynamic_cast`, `VTableGetTypeInfo`, and array-cookie layout.
- Dependencies/integration: selected by `createItaniumCXXABI` based on `TargetCXXABI`; relies on `LowerModule` target widths/layout, CIR pointer arithmetic/record ops/ternary ops, and runtime entrypoints like `__dynamic_cast` and bad-cast helpers described by `DynamicCastInfoAttr`.
- Risks: several NYI/asserted gaps remain, notably Apple ARM64-specific method ABI pieces, pointer authentication, CFI/VFE/WPD hooks, address-space-aware dynamic cast details, and some missing-feature checks; method pointer comparison logic is subtle and ABI-specific.
- Study notes: the file is central for understanding CIR’s ABI concretization. Pay attention to Itanium vs ARM method-pointer encodings, null sentinels (`-1` for data member ptrs, zero-ish rules for method ptrs), and how dynamic cast to `void*` reads vtable slots `[-2]`/`[-1]`-style metadata.
