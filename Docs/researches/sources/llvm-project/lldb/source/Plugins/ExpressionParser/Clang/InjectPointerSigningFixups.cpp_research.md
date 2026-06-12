# Research: sources/llvm-project/lldb/source/Plugins/ExpressionParser/Clang/InjectPointerSigningFixups.cpp

## Purpose
This file implements `lldb_private::InjectPointerSigningFixupCode`, an LLVM IR post-processing pass used by LLDB's Clang expression parser on arm64e targets. Clang can emit `ConstantPtrAuth` constants in global initializers, but LLDB's JIT path does not run the dynamic linker machinery that would normally resolve those signed pointers. The pass rewrites global initializers to contain unsigned pointers and emits a runtime constructor function that signs the stored pointers before evaluated expression code observes them.

## Important APIs/data structures
The main public API is `InjectPointerSigningFixupCode(llvm::Module &M, ExecutionPolicy execution_policy)`, returning `llvm::Error`. Internal helper state includes `ExprStep`, which records a `ConstantExpr` and operand index while walking nested expression constants, and `PtrAuthFixup`, which records the target `GlobalVariable`, the `ConstantPtrAuth`, a GEP path through aggregate initializers, and an expression path through nested `ConstantExpr` wrappers. The implementation uses LLVM IR classes such as `Module`, `GlobalVariable`, `ConstantPtrAuth`, `ConstantAggregate`, `ConstantExpr`, `IRBuilder`, `Function`, and ptrauth intrinsics `llvm.ptrauth.blend` and `llvm.ptrauth.sign`.

## Control flow
`InjectPointerSigningFixupCode` first exits if execution is forbidden or the module target triple is not arm64e. It scans every initialized global with `findPtrAuth`, which recursively descends through aggregate operands and constant-expression operands, building either aggregate GEP indices or expression operand steps until it finds `ConstantPtrAuth`. If no fixups are found, the function exits successfully.

When fixups exist, the pass creates an internal `ptrauth.sign` void function and emits IR for each fixup. Null signed pointers are replaced with null and skipped because they must remain zero. Non-null fixups compute the address being initialized, blend the discriminator with that address when address discrimination is required, and either sign a direct loaded pointer or sign the pointer and replay a surrounding `ConstantExpr` chain as instructions. Each original `ConstantPtrAuth` use is then replaced with the unsigned pointer. The pass finishes by prepending the fixup function to `llvm.global_ctors`, rewriting an existing ctor list when safe or creating a new appending global.

## Dependencies
This file depends on LLVM IR construction and constant APIs, target triple parsing, raw string streams, and LLDB's `ExecutionPolicy` enum exposed through the header. It directly includes `InjectPointerSigningFixups.h`, LLVM IR headers, `llvm/Support/raw_ostream.h`, and `llvm/TargetParser/Triple.h`.

## Integration points
The integration point is the LLDB expression parser's JIT preparation pipeline: callers pass a generated LLVM module before execution. The generated ctor integrates with LLVM's `llvm.global_ctors` convention so the signing fixup runs before other constructors. The pass also integrates with LLVM's arm64e pointer-authentication intrinsic declarations, making it target-specific and no-op for other triples.

## Risks
The pass assumes all `ConstantPtrAuth` cases can be represented either as a GEP path through an aggregate or a replayable `ConstantExpr` path. Existing `llvm.global_ctors` users are a hard failure because the pass only rewrites an unused ctor list. The code mutates constants with `replaceAllUsesWith`, so incorrect sharing assumptions could affect more than the intended initializer. The comment typo "walekd" is harmless, but the transformation itself is sensitive to pointer width because it hardcodes `i64` as `IntPtrTy`, matching arm64e but not intended as a generic pass.

## Test/build signals
Build coverage comes from compiling LLDB's Clang expression parser plugin against LLVM IR APIs that include `ConstantPtrAuth` and ptrauth intrinsics. Useful behavioral tests would construct arm64e expression modules with global ptrauth initializers, nested aggregate initializers, `ConstantExpr` wrappers, null signed pointers, and pre-existing `llvm.global_ctors`. The error path should be exercised with a ctor list that has uses.
