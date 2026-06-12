# Research: sources/llvm-project/flang/lib/Optimizer/OpenACC/Support/FIROpenACCTypeInterfaces.cpp

## Purpose

This file implements external type interfaces that let MLIR OpenACC infrastructure treat FIR reference, heap, pointer, box, and LLVM pointer types as OpenACC mappable or pointer-like types. It also implements FIR-specific generation for OpenACC bounds, privatization, copying, reduction combination, allocation, deallocation, loads, stores, casts, and device-data classification.

## Important APIs/Data Structures

- `OpenACCMappableModel<Ty>` implements mappable behavior for `fir::BaseBoxType`, `fir::ReferenceType`, `fir::HeapType`, and `fir::PointerType`.
- `OpenACCPointerLikeModel<Ty>` implements pointer-like behavior for FIR reference/pointer/heap and LLVM pointer types.
- Command-line options `openacc-use-reduction-combine` and `openacc-use-reduction-combine-all` control when generated reduction combiners use `acc.reduction_combine`.
- Bound generation helpers create `mlir::acc::DataBoundsOp` values from FIR shapes, shape-shifts, boxes, and HLFIR extended values.
- Section helpers build `hlfir.designate` operations from OpenACC bounds and reconstruct section shapes/extents.
- Privatization helpers generate private storage, optional handling, section allocation, descriptor reconstruction, firstprivate copy, combiner code, and cleanup.
- Pointer-like helpers implement simple allocation/free/copy/load/store/cast for statically sized non-box pointees.
- `OpenACCReducibleLogicalModel::getAtomicRMWKind` maps supported logical reductions to atomic RMW kinds.

## Control Flow

Mappability first unwraps FIR pointer or box element types. Size and offset queries reject unsupported dynamic cases, class types, unknown bounds, or dynamic extents, and otherwise use FIR kind mapping plus data layout to compute static sizes. Type categorization unwraps interior pointer computations through `getBaseRef` so array elements and derived-type fields are categorized according to their base object rather than merely as scalar references.

Bounds generation prefers visible `fir.declare` or `hlfir.declare` shape information. If the array has dynamic or unknown shape, it derives bounds from a descriptor through HLFIR extended-value translation and FIR factory helpers. Static arrays fall back to base bounds generation.

`generatePrivateInit` is the most complex path. It optionally guards absent optional variables, rejects unsupported polymorphic or derived-type cases with allocatable/pointer/final components, chooses whole-object versus section allocation, allocates stack or heap storage based on dynamic size and pointer/allocatable status, performs initial assignment when requested, reconstructs descriptors or mutable boxes, and returns an absent value in the optional else path.

`generateCopy` optionally guards optional source presence, designates bounded sections, and emits a no-alias assignment into the private destination. `generateCombiner` chooses either `acc.reduction_combine` or FIR/arith scalar combiner code inside an HLFIR no-alias assignment loop. `generatePrivateDestroy` frees the raw heap address, recomputing the true section allocation address when bounds are present.

Pointer-like operations only handle simple statically sized non-box pointees. Heap pointers allocate with `fir.allocmem` and free with `fir.freemem`; other pointers allocate with `fir.alloca` and only free if the original allocation was heap.

## Dependencies

The file depends on FIR builders, HLFIR tools, directive helpers, intrinsic call helpers, CUF attributes, FIR codegen operations, FIR operations/support/types, FIR context and kind mapping, FIR OpenACC utilities, Flang utility helpers, MLIR arith and OpenACC dialects, builtin module operations, LLVM type switching, and command-line option support.

## Integration Points

These models are core integration points between FIR's Fortran data model and generic OpenACC data/reduction/privatization machinery. They let OpenACC code request variable bounds, private initializers, firstprivate copies, reduction combiners, private destructors, and pointer operations without hard-coding FIR internals in the generic OpenACC dialect.

The implementation also connects CUDA Fortran data attributes to OpenACC device-data classification and uses HLFIR assignment/designation helpers so generated code respects Fortran array sections, descriptors, lower bounds, type parameters, optional arguments, and pointer/allocatable representations.

## Risks

The file contains many explicit unsupported cases. Polymorphic privatization, derived types with allocatable/pointer/final components, dynamic-size simple pointer operations, box pointee pointer-like operations, unlimited polymorphic types, and some bounded size/offset queries return failure or hit `TODO`.

Correctness risks center on descriptor reconstruction, section mock-base computation, optional absent handling, and deallocation of section allocations. Reduction combination must preserve Fortran semantics, especially logical representation and floating min/max NaN behavior; the code avoids `acc.reduction_combine` for cases where generic MLIR behavior may not match Flang.

## Test/Build Signals

Build signals include successful explicit template instantiation for every modeled FIR type. Functional tests should cover generated OpenACC bounds from shape, shape-shift, boxed dynamic arrays, and static arrays; private init/copy/destroy for scalars, arrays, sections, optional variables, pointers, and allocatables; reduction combiners for numeric, complex, logical, and min/max operators; pointer-like allocate/free/copy/load/store/cast; and device-data detection through CUF attributes.
