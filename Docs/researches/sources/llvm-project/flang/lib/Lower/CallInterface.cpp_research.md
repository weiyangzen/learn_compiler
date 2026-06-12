# Research: sources/llvm-project/flang/lib/Lower/CallInterface.cpp

## Purpose

`CallInterface.cpp` translates Fortran procedure characteristics, call sites, and procedure definitions into FIR/MLIR function signatures. It serves both caller-side lowering, where actual arguments are prepared and placed into FIR operands, and callee-side lowering, where function block arguments are mapped back to Fortran dummy/result entities.

The file also handles ABI-sensitive details: implicit versus explicit interfaces, hidden character result arguments, descriptors, procedure pointers, dummy procedures, alternate returns, host association tuples, `BIND(C)`, CUDA/OpenACC attributes, pass-by-value/ref rules, result storage, optional/contiguous/target/asynchronous metadata, and function type creation for procedure designators.

## Important APIs/Data Structures

- `Fortran::lower::CallerInterface` provides caller-side queries and placement methods such as `getMangledName`, `isIndirectCall`, `requireDispatchCall`, `getPassArgIndex`, `placeInput`, `placeAddressAndLengthInput`, `verifyActualInputs`, result/dummy extent and length walkers, and interface-symbol mapping helpers.
- `Fortran::lower::CalleeInterface` provides callee-side procedure identity, characterization, entry block creation, argument mapping, and host association access.
- `Fortran::lower::CallInterface<T>` is the shared CRTP implementation that determines interfaces, creates or finds `mlir::func::FuncOp`, maps passed entities, builds `mlir::FunctionType`, and computes procedure attributes.
- `CallInterfaceImpl<T>` is the internal signature builder. It classifies every result and dummy argument and records FIR placeholders plus `PassedEntity` records.
- `PassedEntity` records how a Fortran entity is passed, including `PassEntityBy` mode, associated Fortran entity, FIR argument/length positions, optional characteristics, and query methods for intent, optionality, contiguity, VALUE, allocatable, finalization, and sequence association.
- `FirPlaceHolder` records pending FIR operand/result type, associated entity position, property such as value/base address/box/boxchar/char length/mutable box, and MLIR argument attributes.
- `SignatureBuilder` reuses `CallInterface` to translate standalone procedure characteristics or designators into `mlir::FunctionType` or declarations when no concrete caller/callee entity mapping exists.

## Control Flow

Caller-side flow starts with `CallerInterface::characterize`, which asks semantic/evaluate characteristics for the procedure reference. If the call has an implicit interface or a same-compilation-unit external that can be called implicitly, it rebuilds dummy argument characteristics from actual arguments. This supports legacy implicit-interface mismatches by preparing the call according to actuals and relying on function casts when needed.

`CallInterface<T>::declare` drives shared setup. Non-main programs are characterized, implicitness is computed, and `determineInterface` fills input/output placeholders and passed-entity metadata. For direct calls, it then looks up or creates the `func.func` using the mangled name and generated function type. New functions receive symbol/procedure attributes, argument attributes, CUDA attributes, launch bounds/cluster dims, and OpenACC routine constructs when present.

`determineInterface` instantiates `CallInterfaceImpl<T>`. For implicit interfaces it calls `buildImplicitInterface`; for explicit interfaces it calls `buildExplicitInterface`. Both paths handle function results first, then dummy arguments. Callee interfaces may append an extra host association tuple argument.

`CallInterfaceImpl` classifies results and arguments:

- Implicit character results are passed as hidden address and length operands and also returned as `fir.boxchar`.
- Derived results that need caller storage set `saveResult`.
- Explicit results may be returned directly, boxed for allocatable/pointer/polymorphic cases, or converted to hidden character result handling.
- Implicit data dummies use `fir.boxchar` for character and references for other non-PDT entities, with special caller-side handling for `%VAL` and `%REF`.
- Explicit data dummies collect attributes, form sequence/reference/heap/pointer/box/class types, and choose mutable box, descriptor box, boxchar, value, or base-address passing.
- Dummy procedures use untyped `fir.boxproc`-based types today, with special tuple handling when character function result length must accompany the procedure.

After declaration, `mapPassedEntities` maps placeholders back to actual MLIR values: callee side maps function block arguments, while caller side maps integer operand positions. `mapBackInputToPassedEntity` records either the primary argument position or separate character length position.

The bottom of the file defines function type helpers. `SignatureBuilder` can translate a procedure designator with `translateSignature`, create declarations via `getOrDeclareFunction`, and compute dummy procedure or dummy procedure pointer types.

## Dependencies

The file depends heavily on Flang evaluate characteristics (`Procedure`, `DummyArgument`, `DummyDataObject`, `DummyProcedure`, `FunctionResult`, `TypeAndShape`), semantic symbols and tools, lowering interfaces (`AbstractConverter`, `Bridge`, `Mangler`, `PFTBuilder`, `StatementContext`, support utilities), FIR builder/type/support APIs, HLFIR/FIR dialect conventions, and MLIR `func::FuncOp`/`FunctionType`.

It also integrates CUDA through CUF attributes and subprogram launch metadata, OpenACC through `genOpenACCRoutineConstruct`, and LLVM/MLIR utilities for symbol tables, attributes, casting, and small vectors.

## Integration Points

This file is central to call lowering. `ConvertCall.cpp` and procedure designator lowering rely on caller-side `PassedEntity` metadata to prepare actuals in the right ABI form. Bridge/PFT lowering relies on callee-side mapping to bind MLIR block arguments to Fortran dummy/result symbols. The mangler and symbol table integration ensure one `func.func` declaration/definition is reused across call sites.

The generated function attributes are consumed later by FIR/LLVM conversion, optimization, debug info, OpenACC/CUDA handling, and runtime lowering. Host association tuple arguments connect internal procedure lowering with host variable capture support. Signature helpers are used for procedure pointers, dummy procedures, indirect calls, and intrinsic procedure designators.

## Risks

The largest risk is ABI correctness. Small changes in pass mode, hidden result arguments, character length handling, descriptor/class wrapping, `VALUE` behavior, or `BIND(C)` exceptions can break binary compatibility or produce calls that callee lowering cannot interpret.

Implicit-interface handling is deliberately permissive and actual-driven. That avoids many legacy-code lowering failures, but it means call-site function types can diverge from visible definitions and require later function casts. Incorrect characteristic reconstruction can still mis-handle omitted arguments, alternate returns, or mismatched actual/dummy categories.

Pattern and attribute assumptions are broad: optional, target, contiguous, asynchronous, CUDA, polymorphic, assumed type/rank/shape, allocatable, pointer, finalization, and sequence association all affect later lowering. Missing a flag can cause aliasing, lifetime, descriptor, or finalization bugs.

Several TODO or conservative paths remain, including derived type length parameters in some result length walks, coarray dummy arguments, and exact procedure types for dummy procedure designators. The untyped dummy procedure approach requires casts at call sites.

## Test/Build Signals

Build coverage is through the `FortranLower` target and successful linkage with FIR/HLFIR, evaluate, semantics, CUF, and OpenACC dependencies.

High-value behavioral tests are FIR/HLFIR checks for function signatures and call operands covering implicit interfaces, explicit interfaces, character results and character dummies, derived/allocatable/pointer/polymorphic results, optional and contiguous arguments, `VALUE` and `BIND(C)`, procedure pointers, dummy procedures with character function results, alternate returns, internal procedures with host association, CUDA launch/data attributes, and OpenACC routine metadata.

Regression signals include mismatched `func.func` types, missing hidden length arguments, incorrect argument attributes, failed `verifyActualInputs`, or FIR verifier/codegen failures around descriptor and result-save handling.
