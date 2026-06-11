# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCall.cpp

Source group: `group-004858-613fb4d125b0`
Grouped report: `Docs/researches/groups/group-004858-613fb4d125b0_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenCall.cpp`
Purpose: call lowering, function signature arrangement, and attribute construction for CIR function definitions and call sites.

Important symbols/configuration:
- `CIRGenFunctionInfo::create` and `CIRGenTypes::getFunctionType` build call signatures from canonical Clang types.
- Call arrangement helpers:
  - `arrangeCXXStructorDeclaration`
  - `arrangeCXXConstructorCall`
  - `arrangeCXXMethodDeclaration`
  - `arrangeCXXMethodType`
  - `arrangeFunctionDeclaration`
  - `arrangeFreeFunctionCall` / `arrangeFreeFunctionType`
- Attribute machinery:
  - `constructAttributeList`
  - `constructFunctionReturnAttributes`
  - `constructFunctionArgumentAttributes`
  - helpers for no-builtin, default attrs, `ZeroCallUsedRegs`, `noundef`, `nofpclass`
- Emission flow:
  - `emitCallArgs` / `emitCallArg`
  - `emitDelegateCallArg`
  - `emitCall`
  - `emitRuntimeCall`
- Supporting logic:
  - `CIRGenCallee::prepareConcreteCallee`
  - `CallArg::getRValue` / `copyInto`
  - `emitAggregateStore`, `emitAnyExprToTemp`, `getVarArgType`

Dependencies:
- Core call/ABI modules: `CIRGenCall.h`, `CIRGenCXXABI.h`, `CIRGenFunction.h`, `CIRGenFunctionInfo.h`
- Clang AST function/method/prototype metadata
- LLVM dialect attrs used on CIR calls (`nonnull`, `align`, `noundef`, `nofpclass`, etc.)
- Many `cir::MissingFeatures` assertions showing incomplete ABI lowering, padding, exceptions, MS ABI, sanitizers, inalloca, musttail, aggregate coercions, and more

Integration role:
- This is the core adapter from Clang semantic call information to CIR call ops and CIR function types.
- It also centralizes function/call-site attribute derivation from language options, target decl attrs, ABI info, and special CUDA kernel naming.
- Handles one notable verifier-compatibility case: if a direct callee symbol’s stored CIR function type differs from the call-site expectation, it demotes to an indirect call through a bitcasted function pointer.

Risks:
- Many ABI/coercion paths are still NYI, especially aggregate coercions, padding, widening integer args, some cleanup/invoke scenarios, and MS-specific evaluation order details.
- Attribute logic is broad and subtle; incorrect mapping of `restrict`, `nonnull`, `noundef`, `dereferenceable`, or floating-point class constraints can silently change optimization/legalization behavior.
- Call emission assumes limited result shapes and mostly direct argument-type agreement; mismatches outside the direct/indirect-call workaround will fail or error.
- Explicit-object member function handling is special-cased in `arrangeCXXMethodDeclaration`; this is a fragile area if more C++23 method forms arrive.

Study notes:
- The file has two major themes: “signature arrangement” and “actual call emission”; read them separately.
- The direct-to-indirect fallback for mismatched function signatures is an important local workaround for asm-renamed/mismatched declarations.
- Attribute construction is as important as the call op itself because later optimization/lowering correctness depends on it.
