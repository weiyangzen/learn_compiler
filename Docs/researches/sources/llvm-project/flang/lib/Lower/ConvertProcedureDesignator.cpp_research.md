# Research: sources/llvm-project/flang/lib/Lower/ConvertProcedureDesignator.cpp

## Purpose

`ConvertProcedureDesignator.cpp` lowers Fortran `evaluate::ProcedureDesignator` nodes into FIR/HLFIR procedure values. It handles direct procedures, dummy procedures, specific intrinsics, procedure pointer components, initial procedure-pointer targets, and dereferencing of passed procedure pointer components.

The file is small but sits on an important call boundary: it produces addresses or boxed procedure values that later call lowering and expression lowering can pass around as normal MLIR values.

## Important APIs and Data Structures

- `convertProcedureDesignator` returns a `fir::ExtendedValue` for a procedure designator. Results are usually function addresses, but character-result dummy procedures may be represented as `fir::CharBoxValue` carrying both procedure address and result length.
- `convertProcedureDesignatorToHLFIR` packages a procedure designator as `hlfir::EntityWithAttributes`, using `fir.boxproc` when needed and a character procedure tuple when a character result length must travel with the procedure pointer.
- `convertProcedureDesignatorInitialTarget` lowers a symbol into an initial target address suitable for procedure-pointer initialization.
- `derefPassProcPointerComponent` designates a procedure pointer component on a passed argument and emits a load.
- Local helpers include `areAllSymbolsInExprMapped`, `designateProcedurePointerComponent`, and `convertProcedurePointerComponent`.

## Control Flow

Lowering first checks whether the procedure is a specific intrinsic. Intrinsics are translated to a signature, remapped from specific to generic intrinsic name, and materialized as an unrestricted intrinsic symbol reference through `fir::AddrOfOp`.

For non-intrinsics, dummy procedures are loaded from `SymMap`; non-dummy procedures are declared or retrieved with `getOrDeclareFunction` and addressed with `fir::AddrOfOp`. If a dummy procedure has a character result represented as a tuple, the address and result length are extracted.

When `mustPassLengthWithDummyProcedure` is true, the lowering attempts to compute the character result length from the procedure result type. It only evaluates the length expression when all referenced symbols are mapped in `SymMap`; otherwise it uses a zero length placeholder so later call sites can resolve assumed result lengths with actual arguments. The returned value becomes `fir::CharBoxValue`.

HLFIR conversion checks for existing variable definitions in `SymMap`, rejects intrinsic procedure pointer targets with a TODO, handles procedure pointer components through component designation, and otherwise boxes raw function addresses into `fir.boxproc`. Host association is preserved by `fir::EmboxProcOp` when `argumentHostAssocs` returns a host value.

## Dependencies

The file depends on Flang evaluate intrinsics, `AbstractConverter`, call interface and signature translation, call lowering helpers, expression-to-HLFIR conversion, variable conversion, support utilities, and `SymMap`.

FIR/HLFIR dependencies include character procedure tuple helpers, intrinsic call symbol references, `fir::AddrOfOp`, `fir::EmboxProcOp`, `fir::BoxAddrOp`, `fir::LoadOp`, `hlfir::DesignateOp`, and variable attribute translation.

## Integration Points

- `ConvertExprToHLFIR.cpp` calls `convertProcedureDesignatorToHLFIR` when expression lowering sees a `ProcedureDesignator`.
- Call lowering depends on `convertProcedureDesignator` results to identify direct function addresses, boxed dummy procedures, and character result lengths.
- `SymMap` provides dummy procedure addresses and existing HLFIR variable definitions for procedure variables.
- `ConvertVariable` and symbol attribute translation define the attributes attached to procedure pointer component designators.
- `convertDataRefToValue` is used to lower the base of a procedure pointer component before applying an HLFIR component designator.

## Risks

Character-result dummy procedure length propagation is delicate. Length expressions can reference dummy arguments that are not meaningful until a call site supplies actuals, so this file conditionally computes lengths and otherwise stores zero. Any change to this protocol must stay synchronized with call lowering.

Procedure pointer components assume the component field exists directly in the record type. The code has a TODO for passing type-bound procedures when semantics rewrites a reference through a parent component and the field is not found.

Intrinsic procedure pointer targets are explicitly unsupported. Dummy procedures are expected to be present in `SymMap`, and missing mappings hit assertions. Packaging as `fir.boxproc` must preserve host associations or internal procedure calls can lose captured context.

## Test and Build Signals

Relevant tests should cover direct external/module procedure designators, dummy procedure arguments, procedure pointers, procedure pointer components, character-result dummy procedures with known and unknown result lengths, intrinsic procedure references, internal procedures with host association, initial procedure pointer targets, and passed-object procedure pointer component dereferencing.

Build failures are likely if signatures, boxproc tuple helpers, `hlfir::DesignateOp`, or symbol attribute APIs change. Runtime/IR tests should check for `fir.address_of`, `fir.emboxproc`, character procedure tuple creation/extraction, and `hlfir.designate` plus `fir.load` for procedure pointer components.
