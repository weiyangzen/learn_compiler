# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCXX.cpp

Source group: `group-004858-613fb4d125b0`
Grouped report: `Docs/researches/groups/group-004858-613fb4d125b0_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCXX.cpp`
Purpose: C++-specific CIR generation for constructors/destructors, static/global variable initialization, destruction, and invariant metadata.

Important symbols/configuration:
- `emitDeclInvariant` and `CIRGenFunction::emitInvariantStart` emit `llvm.invariant.start`-style intrinsic calls when optimizing.
- `emitDeclInit` emits initialization code into a global’s ctor region based on evaluation kind: scalar, complex, or aggregate.
- `emitDeclDestroy` emits teardown into a dtor region, either as a direct destructor call or via generic destroy logic.
- `CIRGenModule::codegenCXXStructor` drives CIR generation for a constructor/destructor function definition.
- `emitCXXSpecialVarDeclInit`, `emitCXXGlobalVarDeclInit`, and `emitCXXStaticLocalVarDeclInit` attach initialization/destruction logic to CIR regions instead of eagerly building helper functions.

Dependencies:
- `CIRGenCXXABI`, `CIRGenFunction`, `CIRGenModule`
- AST `GlobalDecl`, `VarDecl`, `CXXRecordDecl`
- CIR dialect attrs/ops like `LocalInitOp`, ctor/dtor/yield regions
- Many `cir::MissingFeatures` checks around address spaces, OpenMP/OpenCL, ObjC GC, etc.

Integration role:
- Encodes CIR’s design choice to attach ctor/dtor regions directly to globals/static locals, deferring helper-function materialization to later lowering.
- Bridges AST initialization/destruction semantics with CIR region-based representation.
- Consults ABI hooks for destructor registration and structor address/type resolution.

Risks:
- Many paths assume unavailable features are absent: address-space casts for constructors, OpenMP/OpenCL cases, GC, and some destructor registration scenarios.
- Destructor emission has a typed-pointer repair path for narrowed union/global initializer types; this is correctness-critical and easy to regress.
- Region insertion-point management is intricate, especially for reference initialization and invariant insertion before `yield`.

Study notes:
- The main conceptual shift from classic LLVM codegen is region attachment on globals instead of separate synthesized init/dtor functions.
- Focus on `emitCXXSpecialVarDeclInit`: it centralizes most policy decisions for globals vs static locals, constant storage, invariant emission, and destruction.
