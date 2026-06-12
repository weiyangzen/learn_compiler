# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIROpsSupport.h

## Purpose
This C++ header declares and defines utility helpers used by FIR operation implementations and optimization passes. It centralizes FIR-specific memory-effect handling, call classification, attribute names, symbol creation helpers, function/global discovery, attribute tracing through values, allocation-size inquiry, and descriptor continuity checks.

## Important APIs/Data Structures
- `addVolatileMemoryEffects` adds read/write effects on `fir::VolatileMemoryResource` for volatile FIR types.
- `isaCall`, `impureCall`, and `pureCall` classify FIR, dispatch, and MLIR func call operations using the `pure` attribute convention.
- `createFuncOp` and `createGlobalOp` provide get-or-create helpers for module-level function and global symbols.
- Attribute name helpers expose stable string constants such as `fir.contiguous`, `fir.optional`, `fir.target`, `fir.asynchronous`, `fir.volatile`, `fir.host_assoc`, `fir.host_symbol`, `fir.internal_name`, `fir.has_lifetime`, `access_groups`, `adapt.valuebyref`, and procedure attribute names.
- Analysis helpers include `hasHostAssociationArgument`, `isInternalProcedure`, `valueHasFirAttribute`, `valueMayHaveFirAttributes`, `anyFuncArgsHaveAttr`, `getIntIfConstant`, `isDummyArgument`, `getAllocaByteSize`, `reboxPreservesContinuity`, and `isContiguousEmbox`.
- Procedure flag helpers use `fir::FortranProcedureFlagsEnumAttr` and `bitEnumContainsAny` to query call/procedure attributes such as `bind_c`.

## Control Flow
Most functions are direct predicates or declarations implemented elsewhere. Inline helpers branch on MLIR dyn-casts, attributes, and type ranges. Attribute tracing helpers are documented to follow function arguments, allocation ops, `fir.address_of` of globals, and loaded boxes; the conservative variant returns true when it cannot prove absence of tracked attributes.

## Dependencies
The header includes `FIROps.h`, `mlir/Dialect/Func/IR/FuncOps.h`, and `mlir/IR/BuiltinOps.h`. It depends on FIR generated op classes (`CallOp`, `DispatchOp`, `GlobalOp`, `AllocaOp`, `EmboxOp`, `ReboxOp`), FIR type predicates, `KindMapping`, MLIR symbol/module/function APIs, MLIR data layout, and memory effect resources.

## Integration Points
Operation implementations use these helpers to add precise volatile effects, classify calls, create declarations in modules, and interpret FIR attributes. Optimization and analysis passes use the attribute name constants and value tracing routines to preserve Fortran semantics for optional, target, volatile, asynchronous, host-associated, dummy, and procedure properties. Descriptor continuity helpers feed array optimization and temporary repacking decisions.

## Risks
Call purity is attribute-driven, so missing or incorrectly propagated `pure` attributes can cause overly conservative or unsound optimization behavior. Attribute name helpers are string contracts with generated IR and other passes; renaming them without migration breaks cross-pass communication. Conservative attribute tracing may inhibit optimizations, while under-tracing would violate Fortran aliasing and attribute semantics. Volatile memory effects must remain aligned with FIR type volatility or passes may reorder accesses incorrectly.

## Test/Build Signals
Build validation comes from C++ compilation of FIR operation implementations and passes including this header. Behavioral tests should cover volatile load/store effect modeling, pure versus impure calls, host association detection, FIR attribute propagation through values, constant extraction, allocation byte-size queries, and `embox`/`rebox` contiguity recognition in Flang/FIR lit tests.
