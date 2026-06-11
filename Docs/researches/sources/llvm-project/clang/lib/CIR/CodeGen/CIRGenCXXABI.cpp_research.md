# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCXXABI.cpp

Source group: `group-004858-613fb4d125b0`
Grouped report: `Docs/researches/groups/group-004858-613fb4d125b0_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCXXABI.cpp`
Purpose: shared base implementation for ABI-dependent C++ codegen behaviors, supplying common defaults and helpers.

Important symbols/configuration:
- `addImplicitConstructorArgs` inserts ABI-provided prefix/suffix constructor args into a `CallArgList`.
- `buildThisParam` synthesizes the implicit `this` parameter decl and records it in `CIRGenFunction`.
- `loadIncomingCXXThis` and `setCXXABIThisValue` manage the `this` pointer flow in CIRGen.
- `getArrayCookieSize` / `requiresArrayCookie` provide common array-new cookie policy.
- `emitReturnFromThunk` emits a scalar/complex thunk return through normal RValue handling.
- `getCXXDestructorLinkage` defaults to module linkage rules.

Dependencies:
- `CIRGenCXXABI.h`, `CIRGenFunction`
- AST C++ declarations and expressions: constructors, new-expr, method decls, destructors

Integration role:
- Supplies reusable ABI-neutral logic used by concrete ABI implementations.
- Stores/owns the `MangleContext`, tying ABI codegen to name mangling.
- Establishes conventions for hidden `this`, structor implicit args, cookies, catch-all type info, and thunk returns.

Risks:
- Several behaviors are deliberately minimal defaults; concrete ABIs must override many operations correctly.
- `requiresArrayCookie` only reflects the visible policy here; concrete ABI cookie layout is elsewhere.
- `buildThisParam` relies on synthetic decl creation and `CIRGenFunction` side state, so downstream code must keep those invariants intact.

Study notes:
- Read this alongside the header: the cpp gives the “default ABI” pieces, while the header shows the full required surface area for a real ABI.
- The constructor-arg insertion helper is especially useful for understanding how ABI extras are spliced around user arguments.
