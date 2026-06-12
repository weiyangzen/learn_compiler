# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Support/FIROpenACCOpsInterfaces.cpp

## Purpose

This file implements external operation interfaces that let generic OpenACC infrastructure understand FIR and HLFIR operations. The models describe views, partial entity access, globals, indirect symbol references, rematerialization candidates, and operation movement rules for OpenACC regions.

## Important APIs/Data Structures

- `ReductionInitOpFortranObjectViewModel` models the result of `acc.reduction_init` as a view of the pass-through allocation returned by the operation's region control-flow paths.
- `PartialEntityAccessModel` specializations expose base entities for `fir.array_coor`, `fir.coordinate_of`, `hlfir.designate`, `fir.declare`, and `hlfir.declare`; declaration models also distinguish complete views from storage-backed partial views.
- `AddressOfGlobalModel` maps `fir.addr_of` to its symbol attribute.
- `GlobalVariableModel` reports FIR global constness, initialization regions, and CUF device data status.
- `OutlineRematerializationModel<fir::ConvertOp>` allows pointer-to-integer-like converts to be rematerialized during outlining.
- `IndirectGlobalAccessModel` specializations collect symbols referenced by operations such as `fir.alloca`, `fir.embox`, `fir.rebox`, `fir.type_desc`, and `fir.use`.
- `OperationMoveModel` specializations define which operations can move from or out of OpenACC loop/compute operations.

## Control Flow

View-source recovery for `acc.reduction_init` asks the `RegionBranchOpInterface` for predecessor values returned to the parent and asserts that all possible result values are the same allocation.

Partial entity models are direct casts to the known FIR/HLFIR operation type, followed by selecting the base operand. For declarations, storage takes precedence because it indicates a partial view; absence of storage means the memref is the complete view.

Indirect symbol collection for derived type descriptors first normalizes the type to a FIR derived type. If a symbol table is available, it looks up the descriptor global by descriptor name or assembly name and recursively walks nested `fir.addr_of` operations to collect referenced globals. `fir.use` collects explicit `only` and rename symbol references.

Operation movement rules allow movement from descendants into OpenACC loop, kernels, parallel, and serial operations. Moving out of `acc.loop` is disallowed when a candidate uses one of the loop data operands. Moving out of compute operations is allowed only for candidates whose operands and results are FIR trivial types.

## Dependencies

The file depends on its FIR OpenACC operation-interface declarations, CUF attributes, FIR operations, HLFIR operations, Flang internal name utilities, MLIR symbol tables, MLIR control-flow interfaces, and LLVM small-set containers.

## Integration Points

These external models are used by OpenACC outlining, privatization, symbol capture, and motion logic. They let generic OpenACC passes reason about FIR's representation of arrays, descriptors, derived-type descriptors, module use statements, globals, and address computations.

The derived-type descriptor collection is especially important for device outlining: a FIR operation that mentions a derived type can implicitly require descriptor globals that are not direct operands of the OpenACC operation.

## Risks

Several methods rely on assertions about operation shapes, such as `acc.reduction_init` returning one result and all result paths using the same allocation. If upstream operation contracts change, these assumptions can become invalid.

Movement rules are conservative for compute regions but more permissive for descendant movement. Incorrectly moving an operation that depends on OpenACC data operands could break privatization or data environment assumptions. Descriptor symbol collection can also miss dependencies if descriptor names or nested references are represented differently than expected.

## Test/Build Signals

Build signals include successful template specialization linkage for all modeled operations. Functional tests should cover reduction-init view tracing, declaration storage versus complete view handling, recursive derived-type descriptor symbol discovery, `fir.use` symbol extraction, CUF device global detection, and operation hoisting restrictions around `acc.loop` data operands.
