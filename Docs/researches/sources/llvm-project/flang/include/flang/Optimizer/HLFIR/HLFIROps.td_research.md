# Research: sources/llvm-project/flang/include/flang/Optimizer/HLFIR/HLFIROps.td

## Purpose
`HLFIROps.td` defines the HLFIR operation set used to model high-level Fortran variables, expressions, transformational intrinsics, character operations, elemental expressions, copy-in/copy-out lifetimes, and ordered assignment constructs before lowering to FIR.

## Important APIs/data structures
The file defines `hlfir_Op` as the dialect operation base and many concrete ops. Major groups include declaration/designation ops (`hlfir.declare`, `hlfir.designate`, `hlfir.parent_comp`), assignment (`hlfir.assign`), character operations (`concat`, `cmpchar`, `char_trim`, `set_length`, `get_length`, `char_extremum`), transformational intrinsics (`all`, `any`, `count`, `sum`, `product`, `maxval`, `minval`, `minloc`, `maxloc`, `dot_product`, `matmul`, `transpose`, `cshift`, `eoshift`, `reshape`), expression lifetime ops (`associate`, `end_associate`, `as_expr`, `destroy`, `copy_in`, `copy_out`), elemental ops (`elemental`, `yield_element`, `apply`), shape helpers (`shape_of`, `get_extent`), ordered assignment interfaces and ops (`region_assign`, `forall`, `forall_mask`, `where`, `elsewhere`, `yield`, `elemental_addr`, `forall_index`, `exactly_once`), and `eval_in_mem`.

## Control flow
The file is declarative TableGen, but it defines IR control flow through regions and terminators. Elemental expressions have one body region yielding an element. Ordered assignments use regions to separate RHS/LHS evaluation, masks, cleanup, and address production so lowering can preserve Fortran assignment ordering. Many ops declare verifiers and custom assembly to enforce rank, type, lifetime, and region invariants.

## Dependencies
It includes HLFIR base definitions, CUF attributes, FIR types/attributes, Fortran variable interfaces, arithmetic interfaces, and builtin attributes. It relies on MLIR side-effect, type, region, and interface machinery.

## Integration points
Generated op classes are exposed by `HLFIROps.h`. HLFIR bufferization, intrinsic lowering, ordered assignment lowering, expression simplification, and conversion to FIR consume these definitions. TableGen constraints connect directly to type predicates from `HLFIRDialect.h`.

## Risks
This is a high-blast-radius file: changing operands, results, memory effects, region structure, or verifiers affects parser compatibility, pass legality, and lowering correctness. Memory-effect annotations are especially important because MLIR optimizations may reorder pure-looking operations.

## Test/build signals
Signals include successful TableGen generation of op/interface `.inc` files, parser/printer tests for custom assembly, verifier tests for invalid operand/rank/region forms, and pipeline tests for bufferization, intrinsic lowering, ordered assignment lowering, and HLFIR-to-FIR conversion.
