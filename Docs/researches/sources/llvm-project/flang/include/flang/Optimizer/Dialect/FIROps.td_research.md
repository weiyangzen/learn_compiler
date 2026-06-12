# Research: sources/llvm-project/flang/include/flang/Optimizer/Dialect/FIROps.td

## Purpose
This TableGen file is the central declaration point for FIR dialect operations. It defines the `fir_Op` base class, reusable operation families, type constraints, builders, custom assembly hooks, verifier hooks, region contracts, side-effect annotations, and interface attachments for the FIR IR used by Flang lowering and optimization.

## Important APIs/Data Structures
- Base operation classes: `fir_Op`, `fir_SimpleOp`, `fir_OneResultOp`, `fir_SimpleOneResultOp`, and region-oriented helpers such as `region_Op`.
- Memory operations: `fir.alloca`, `fir.allocmem`, `fir.freemem`, `fir.load`, `fir.store`, `fir.copy`, `fir.save_result`, `fir.undefined`, and `fir.zero_bits` model FIR memory SSA and temporary storage.
- Control flow and terminators: switch-style terminators (`fir.select`, `fir.select_rank`, `fir.select_case`, `fir.select_type`), `fir.unreachable`, `fir.end`, `fir.result`, `fir.do_loop`, `fir.if`, and `fir.iterate_while`.
- Descriptor and box operations: `fir.embox`, `fir.rebox`, `fir.rebox_assumed_rank`, `fir.emboxchar`, `fir.emboxproc`, `fir.unboxchar`, `fir.unboxproc`, `fir.box_addr`, `fir.box_dims`, `fir.box_rank`, `fir.box_tdesc`, and related inquiry ops.
- Array SSA and coordinate operations: `fir.array_load`, `fir.array_fetch`, `fir.array_update`, `fir.array_modify`, `fir.array_access`, `fir.array_amend`, `fir.array_merge_store`, `fir.array_coor`, `fir.coordinate_of`, `fir.extract_value`, `fir.insert_value`, shapes, shifts, slices, field indexes, and length parameter indexes.
- Procedure and symbol operations: `fir.call`, `fir.dispatch`, `fir.string_lit`, arithmetic/logical/complex ops, `fir.address_of`, `fir.convert`, `fir.bitcast`, `fir.type_desc`, `fir.global`, `fir.global_len`, `fir.type_info`, `fir.dt_entry`, and `fir.dt_component`.
- Variable/debug and locality operations: `fir.declare`, `fir.declare_value`, `fir.dummy_scope`, `fir.pack_array`, `fir.unpack_array`, `fir.local`, `fir.declare_reduction`, `fir.do_concurrent`, and `fir.do_concurrent.loop`.

## Control Flow
The file is organized by operation family: memory SSA, branch-like terminators, descriptors, arrays and coordinates, region operations, calls, arithmetic/conversion/symbols, globals/type info, declarations, temporary array packing, locality/reduction, and `do concurrent`. Control-flow ops express MLIR regions, terminators, branch successors, and loop interfaces. Region verifiers and custom assembly are used where operands are segmented, regions have implicit terminators, or Fortran-specific syntax needs canonical FIR printing.

## Dependencies
The file includes MLIR arithmetic, LLVM attribute definitions, memory-slot and view-like interfaces, builtin attributes, FIR dialect/type/attribute definitions, CUF attributes, `FortranVariableInterface.td`, `FirAliasTagOpInterface.td`, and `SafeTempArrayCopyAttrInterface.td`. It depends heavily on MLIR traits such as `AttrSizedOperandSegments`, `NoMemoryEffect`, `MemoryEffects`, `Terminator`, `Symbol`, `IsolatedFromAbove`, `LoopLikeOpInterface`, and allocation/promotion interfaces.

## Integration Points
Generated declarations and definitions from this file are consumed by FIR C++ headers and implementations, parsers/printers, verifiers, canonicalizers, conversions, alias analysis, debug-info preservation, and lowering from HLFIR/FIR to LLVM. The operation definitions attach interfaces such as `PromotableAllocationOpInterface`, `PromotableOpInterface`, `FortranVariableStorageOpInterface`, `FortranObjectViewOpInterface`, `FirAliasTagOpInterface`, and `SafeTempArrayCopyAttrInterface` so later passes can reason about variables, alias tags, temporaries, regions, memory effects, and loop induction variables.

## Risks
The file is a high-blast-radius schema file: changing operand order, segment attributes, assembly formats, traits, or verifier expectations can break textual IR, generated C++ APIs, lowering, canonicalization, and tests across Flang. Memory effects are especially sensitive because FIR uses them to model stack/heap/debugging/volatile resources and temporary array copy behavior. Descriptor, box, and array operations encode Fortran ABI assumptions; seemingly small type constraint changes can affect assumed-rank, polymorphic, pointer, allocatable, and character lowering.

## Test/Build Signals
The primary build signal is successful MLIR TableGen generation for FIR operation declarations/definitions, followed by C++ compilation of FIR dialect implementation files that include the generated `.inc` output. Functional signals come from FIR parser/printer tests, verifier diagnostics, Flang lowering tests, conversion tests, alias-analysis tests, debug-info tests, and temporary array repacking tests. Because this file is only a declaration source, meaningful validation requires rebuilding generated headers and running FIR/Flang lit tests that exercise textual FIR syntax and verifier paths.
