# Research: sources/llvm-project/clang/lib/Sema/SemaCast.cpp

Source group: `group-004965-1d841b651c4a`
Grouped report: `Docs/researches/groups/group-004965-1d841b651c4a_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaCast.cpp`

Purpose: semantic analysis for all major cast forms in C and C++: named casts, C-style/functional casts, `__builtin_bit_cast`, address-space casts, and many target-/language-specific extensions and warnings.

Important symbols:
- `CastOperation` is the central state machine. It stores source/destination types, result/value kind, `CastKind`, source ranges, placeholder state, and exposes `Check*` methods for each cast family.
- `TryCastResult` and `CastType` encode cast-attempt outcomes and diagnostic flavor.
- `CheckDynamicCast`, `CheckConstCast`, `CheckReinterpretCast`, `CheckStaticCast`, `CheckCXXCStyleCast`, `CheckCStyleCast`, `CheckBuiltinBitCast`, and `CheckAddrspaceCast` are the top-level semantic handlers.
- `TryStaticCast`, `TryConstCast`, `TryReinterpretCast`, `TryAddressSpaceCast`, plus helpers like `TryStaticDowncast`, `TryStaticImplicitCast`, and `TryLValueToRValueCast`, encode the rule ordering from the standards.
- `CastsAwayConstness` and `unwrapCastAwayConstnessLevel` implement a nuanced qualifier-stripping analysis across pointers, references, arrays, member pointers, and ObjC lifetime qualifiers.
- Numerous diagnostic helpers catch risky but permitted cases: `DiagnoseReinterpretUpDownCast`, `checkCastFunctionType`, `DiagnoseCallingConvCast`, `CheckCompatibleReinterpretCast`, `DiagnoseCastQual`, `DiagnoseBadFunctionCast`, `CheckNoDeref`.

Dependencies and integration:
- Very broad dependency surface: AST types/records/layout, initialization sequence machinery, Objective-C ARC checks, target info, HLSL/AMDGPU/RISCV helpers, vector/matrix rules, and diagnostics.
- Resulting `CastExpr` nodes are built through `BuildCXXNamedCast`, `BuildBuiltinBitCastExpr`, `BuildCStyleCastExpr`, and `BuildCXXFunctionalCastExpr`.
- Integrates with placeholder resolution, overload resolution, template specialization fixing, and language extensions across OpenCL, SYCL device, AltiVec, HLSL, ObjC ARC, Microsoft ABI, SVE/RVV, and WebAssembly table restrictions.

Risks / edge cases:
- Cast rule ordering is critical, especially for C-style casts where the implementation intentionally tries `const_cast`, then addrspace/static, then reinterpret semantics in standard order.
- The file mixes hard errors, extensions, warnings, and deferred target-specific legality checks; small changes can alter diagnostics without changing AST shape.
- Constness stripping analysis is sophisticated and easy to break for nested arrays/pointers/member pointers or ObjC lifetime qualifiers.
- Many platform-specific exceptions exist: Windows `FARPROC`, Microsoft calling conventions, OpenCL overlapping address spaces, CUDA/HLSL/ObjC pathways. Regressions can be target-mode specific.

Study notes:
- `CastOperation` is the right entry point for understanding flow; nearly all cast-building APIs construct one and delegate.
- For C++ casts, the `Try*` helpers model standard wording and ordering more directly than the top-level `Check*` methods.
- This file is both semantic validator and diagnostic policy layer; many functions exist primarily to preserve good diagnostics for borderline-valid code.
