# Research: sources/llvm-project/clang/lib/CodeGen/CGPointerAuth.cpp

Source group: `group-004884-34c97c44439b`
Grouped report: `Docs/researches/groups/group-004884-34c97c44439b_research.md`

## `sources/llvm-project/clang/lib/CodeGen/CGPointerAuth.cpp`
- Purpose: common IR-generation support for pointer authentication, including discriminator computation, signing/auth/resigning flows, constant signed pointers, and vtable/function/member-function pointer policy.
- Important symbols and logic:
  - `CodeGenModule::getPointerAuthOtherDiscriminator`: resolves schema “other” discrimination from type, declaration, or constant sources.
  - `getPointerAuthDeclDiscriminator`: memoized stable 16-bit discriminator from mangled names; special-cases LLDB asm labels to recover the original C++ mangling.
  - `getFunctionPointerAuthInfo`, `getMemberFunctionPointerAuthInfo`, `getPointerAuthInfoForType/PointeeType`: derive default signing policy from pointee/type categories.
  - `CodeGenFunction::EmitPointerAuthInfo` overloads: materialize concrete auth info, including address discrimination blending via `llvm.ptrauth_blend`.
  - `EmitOrigPointerRValue` and `emitLoadOfOrigPointerRValue`: recover a pointer value plus its current auth state, trying to avoid unnecessary load/resign churn.
  - `emitPointerAuthResign` and `emitPointerAuthResignCall`: central transformation path for auth/sign/resign, with null-preserving control flow and `llvm.ptrauth.resign` usage when both sides are sign-and-auth.
  - `EmitPointerAuthQualify`, `EmitPointerAuthUnqualify`, `EmitPointerAuthCopy`: storage-qualification-aware helpers for stores/copies.
  - Constant helpers: `getConstantSignedPointer`, `getFunctionPointer`, `getMemberFunctionPointer`.
  - Vtable support: `computeVTPointerAuthentication`, `getVTablePointerAuthentication`, `getVTablePointerAuthInfo`.
  - Address/LValue integration: `authPointerToPointerCast`, `getAsNaturalAddressOf`, `Address::getResignedAddress`, `LValue::emitResignedPointer`.
- Dependencies visible here:
  - Uses CodeGen ABI/mangling facilities, constant emission helpers, LLVM ptrauth intrinsics/constants, and LLVM value-tracking for known-nonzero checks.
  - Integrates with Clang type/attribute machinery, especially pointer-auth qualifiers and `VTablePointerAuthenticationAttr`.
- Integration role:
  - Centralizes pointer-auth policy so the rest of CodeGen can ask for “natural” or qualified pointer forms without duplicating discriminator/signing logic.
  - Connects frontend schema/qualifier attributes to LLVM IR intrinsics and constant encodings, which is ABI-critical for ARM pointer-authenticated platforms.
- Risks / sharp edges:
  - Correctness hinges on matching key/discriminator/authentication-mode policy at every load/store/cast boundary; small mismatches cause authentication failures rather than ordinary miscompiles.
  - Null handling is subtle: `emitPointerAuthResign` explicitly avoids sending null through resign paths when required.
  - LLDB mangling special-case shows discriminator stability depends on cross-tool agreement, not just local AST identity.
- Study notes:
  - The core mental model is “pointer value + current auth policy -> resign to destination policy only when needed.”
  - Focus on the distinction between abstract schema (`PointerAuthSchema` / qualifiers) and concrete `CGPointerAuthInfo` with an actual discriminator value.
