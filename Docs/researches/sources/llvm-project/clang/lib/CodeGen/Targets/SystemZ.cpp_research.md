# Research: sources/llvm-project/clang/lib/CodeGen/Targets/SystemZ.cpp

Source group: `group-004897-d8f90294772f`
Grouped report: `Docs/researches/groups/group-004897-d8f90294772f_research.md`

## `sources/llvm-project/clang/lib/CodeGen/Targets/SystemZ.cpp`
- Purpose: implements SystemZ ABI classification, varargs lowering, vector-ABI visibility tracking, and constrained-FP builtin lowering via the `s390_tdc` intrinsic.
- Important symbols: `SystemZABIInfo` decides promotion, vector eligibility, float-like/single-element struct coercion, and indirect passing; `EmitVAArg()` models the SystemZ `va_list` register-save/overflow-area layout; `SystemZTargetCodeGenInfo::isVectorTypeBased()` recursively detects whether a visible declaration exposes the vector ABI.
- Dependencies: Clang AST queries (`RecordDecl`, `CXXRecordDecl`, `NoUniqueAddressAttr`), `clang/Basic/Builtins.h`, LLVM `IntrinsicsS390.h`, module flags, and `SwiftABIInfo`.
- Integration role: `setTargetAttributes()` adds the `"s390x-visible-vector-ABI"` module flag once any externally visible object/function requires it; `computeInfo()` also marks variadic vector arguments as ABI-visible because forwarded `va_list`s can expose layout.
- Risks: recursive type scanning uses mutable cached state (`SeenTypes`, `HasVisibleVecABIFlag`) inside a logically const target info object; correctness depends on that cache being monotonic and safe for this use. The ABI distinction between vector support, soft-float mode, and “vector-like” single-element structs is subtle and easy to mismatch with GCC.
- Study notes: `GetSingleElementType()` is broader than `isSingleElementStruct()` in some ways and narrower in others; that distinction matters for float/vector coercion. `EmitVAArg()` is the best place to learn actual register save area offsets and padding conventions.
