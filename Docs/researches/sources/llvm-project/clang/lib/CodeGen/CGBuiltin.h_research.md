# Research: sources/llvm-project/clang/lib/CodeGen/CGBuiltin.h

Source group: `group-004873-7a038261d121`
Grouped report: `Docs/researches/groups/group-004873-7a038261d121_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGBuiltin.h`
Purpose: small shared header for builtin-emission helpers inside Clang CodeGen, especially MSVC-style intrinsics and common LLVM intrinsic wrappers.

Important symbols/configuration:
- `CodeGenFunction::MSVCIntrin`: centralized enum for MSVC intrinsics shared across x64/ARM/AArch64 paths.
- `emitBuiltinWithOneOverloadedType<N>`: emits an intrinsic call where only arg 0 determines the overloaded LLVM intrinsic type; gathers `N` scalar args and calls `CGM.getIntrinsic(...)`.
- Declarations for conversion/atomic helpers: `EmitToInt`, `EmitFromInt`, `CheckAtomicAlignment`, `MakeBinaryAtomicValue`, `EmitOverflowIntrinsic`, `MakeAtomicCmpXchgValue`, `emitUnaryMaybeConstrainedFPBuiltin`.

Dependencies:
- Relies on `CodeGenFunction.h`, LLVM IR types/intrinsics, and Clang AST call expressions.
- Assumes `CodeGenFunction`/`CodeGenModule` provide scalar emission and intrinsic lookup.

Integration role:
- Shared utility surface for builtin lowering implemented elsewhere in CodeGen.
- Concentrates ABI-sensitive atomic/overflow/intrinsic helper signatures in one place.

Risks:
- `emitBuiltinWithOneOverloadedType` hardcodes the assumption that only the first argument controls overload resolution.
- Atomic helpers imply alignment/order correctness requirements; misuse would silently produce wrong IR semantics.

Study notes:
- Follow call sites of `MSVCIntrin` and these helpers in builtin lowering sources to see architecture-specific dispatch.
- Constrained FP behavior is intentionally split from normal intrinsic emission.
