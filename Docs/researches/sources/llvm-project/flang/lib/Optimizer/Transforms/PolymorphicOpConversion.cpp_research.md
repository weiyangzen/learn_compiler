# Research: sources/llvm-project/flang/lib/Optimizer/Transforms/PolymorphicOpConversion.cpp

## Purpose

This file lowers FIR polymorphic operations into lower-level FIR and CFG operations. It converts `fir.select_type` into a conditional branch ladder and lowers `fir.dispatch` into a dynamic function-pointer call through derived-type runtime type information and binding tables.

## Important APIs and data structures

The main pass is `PolymorphicOpConversion`, derived from `fir::impl::PolymorphicOpConversionBase`.

`BindingTable` maps method names to binding-table indexes for one derived type. `BindingTables` maps type-info symbol names to their binding tables. `buildBindingTables` reconstructs these maps from module-level `fir::TypeInfoOp` and nested `fir::DTEntryOp` operations and also finds the builtin type descriptor type.

Conversion patterns are `SelectTypeConv` for `fir::SelectTypeOp` and `DispatchOpConv` for `fir::DispatchOp`.

Important helpers include `getTypeDescriptorTypeName`, `SelectTypeConv::genTypeDescCompare`, `SelectTypeConv::genTypeLadderStep`, and `SelectTypeConv::collectAncestors`.

## Control flow

`runOnOperation` scans the module to build binding tables, inserts both conversion patterns, marks affine, control-flow, FIR, and func dialects legal, marks `SelectTypeOp` and `DispatchOp` illegal, and applies partial conversion.

`DispatchOpConv` resolves the declared record type of the passed object, finds the method index in the binding table, obtains the selector's type descriptor through `fir.box_tdesc`, converts it to the builtin derived-type descriptor, loads the binding array, indexes the selected binding, loads the C function pointer address, converts it to the MLIR function type matching the dispatch operands/results, and replaces `fir.dispatch` with an indirect `fir.call`.

`SelectTypeConv` orders type guards according to Fortran SELECT TYPE rules: exact type guards first, class guards ordered so extensions precede ancestors, then default. It then emits a chain of comparisons and conditional branches. Exact intrinsic/character cases compare type codes; exact derived-type cases compare type descriptor addresses. Class guards call the runtime `ClassIs` predicate.

## Dependencies

The file depends on Flang builtin module naming, FIR dialect support, type-code helpers, internal names, runtime derived API names, semantics runtime type-info constants, MLIR affine, arith, cf, func dialects, and dialect conversion. It also relies on generated type-info operations being present in the module.

## Integration points

This pass runs after FIR has type-info and dispatch-table metadata but before code generation needs plain CFG and call operations. It bridges FIR polymorphism to Fortran runtime type descriptors and indirect calls. Runtime calls created for class tests are marked with the FIR runtime attribute.

## Risks

Missing or malformed type-info operations cause conversion errors or assertions. Dispatch conversion assumes a binding-table index reconstructed from `fir.type_info` matches the runtime binding array layout. SELECT TYPE ordering has subtle Fortran semantic requirements; errors in ancestor collection or ordering can execute the wrong branch.

The conversion contains assertions for expected record types and type-info availability, so invalid IR can crash in assertion-enabled builds. Runtime class tests are inserted by name and signature; ABI drift in `ClassIs` would affect correctness.

## Test and build signals

Tests should cover dynamic dispatch through inherited and overridden bindings, missing binding diagnostics, SELECT TYPE with exact intrinsic, exact derived, class guards with inheritance, and default guards. Build signals include availability of generated `Passes.h.inc`, FIR type-info ops, builtin type descriptor names, and the runtime `ClassIs` symbol.
