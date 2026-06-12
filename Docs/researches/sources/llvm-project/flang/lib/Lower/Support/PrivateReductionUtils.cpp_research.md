# Research: sources/llvm-project/flang/lib/Lower/Support/PrivateReductionUtils.cpp

## Purpose

`PrivateReductionUtils.cpp` builds initialization and cleanup regions for by-reference OpenMP privatization, OpenMP reductions, and `DO CONCURRENT` reductions. It handles trivial values, boxed scalars and arrays, allocatables, pointers, characters, polymorphic arrays, CUDA device allocatables, derived-type initialization/finalization, shape-shift construction, and cleanup deallocation.

The file provides the allocation/initialization backbone that reduction declaration generation and privatization lowering rely on for nontrivial Fortran entities.

## Important APIs and Data Structures

- `populateByRefInitAndCleanupRegions` is the public entry point. It fills init and cleanup regions for a given declaration operation kind, symbol, mold argument, allocated private argument, optional scalar init value, and OpenMP-versus-DO-CONCURRENT yield mode.
- `getShapeShift` builds `fir.shape_shift` values from static extents or runtime box dimensions, with options for default lower bounds.
- `PopulateInitAndCleanupRegionsHelper` owns the decision tree and shared state for region population.
- `createCleanupRegion` emits cleanup code for heap/box allocations, boxchars, CUDA managed descriptors, and finalizable derived types.
- Helper routines detect finalization and default initialization, collect length parameters, generate zero-rank shapes for null boxes, and initialize derived-type boxes via runtime calls.
- The `enable-gpu-heap-alloc` command-line option controls whether dynamically sized GPU arrays may use heap allocation instead of stack allocation.

## Control Flow

`populateByRefInitAndCleanupRegions` constructs a helper, delegates to its main decision tree, then removes a dead load of the mold argument when possible. The helper first rejects assumed-rank entities, handles trivial types with simple store/yield, then branches on boxed, boxchar, unboxed character, and unboxed derived types.

For boxed values, it may allocate CUDA descriptors in managed memory, load length parameters, initialize private pointers to null boxes, handle unallocated allocatable molds, allocate stack or heap temporaries, build boxes with shape/lower-bound information, initialize or clone derived types, store the new box into the private descriptor, create cleanup regions when heap lifetime requires it, and yield the private value. Boxed arrays use either a polymorphic allocation path or `createTempFromMold`/`createStackTempFromMold`, then rebox or embox with `fir.shape_shift`.

Cleanup regions create one block with the private value as an argument. They deallocate mutable boxes through lowering support when possible, otherwise extract raw addresses and free heap memory, free CUDA descriptors for non-default allocators, free boxchar heap storage, or embox/finalize unboxed derived types. The region yields `omp.yield` for OpenMP and `fir.yield` for `DO CONCURRENT`.

## Dependencies

The file depends on `AbstractConverter`, allocation lowering, CUDA lowering, variable conversion helpers, FIR/HLFIR builders and dialect operations, runtime derived-type initialization/destruction helpers, semantic symbols/type queries, OpenMP dialect yields, and FIR type utilities.

It also depends on `DeclOperationKind` classification from the support header and on temporary creation helpers such as `createTempFromMold`, `createStackTempFromMold`, `genVariableRawAddress`, and `hlfir::genLengthParameters`.

## Integration Points

- `ReductionProcessor.cpp` calls `populateByRefInitAndCleanupRegions` when creating by-reference reduction initializer, allocation, and cleanup regions.
- OpenMP privatization lowering uses the same entry point for private/firstprivate/local-init declarations.
- `getShapeShift` is also used by OpenMP utility code and reduction combiners to index boxed arrays with correct extents/lower bounds.
- CUDA lowering integrates through allocator index and data attribute helpers for device allocatable descriptors.
- Runtime derived-type support integrates through initialize, clone, destroy, and finalization checks.

## Risks

Lifetime management is the main risk. Choosing stack versus heap incorrectly can break delayed task execution, nested-loop privatization, or GPU execution. The code explicitly notes that boxchar heap allocation for delayed tasks deviates from the intended design.

Boxed allocatable/pointer handling must preserve null state, descriptor rank, lower bounds, length parameters, allocator metadata, and polymorphic type information. Missing cleanup creates leaks; premature cleanup can invalidate private values. Derived-type initialization differs between firstprivate and other privatization/reduction cases, especially when allocatable components require clone initialization.

Unsupported cases include assumed-rank privatization, deallocation of boxes with length parameters in one cleanup path, reductions of boxed derived types, and other unsupported boxed type combinations. Several paths use TODO/fatal diagnostics.

## Test and Build Signals

Tests should cover trivial scalar reductions/private variables, by-reference initialization with scalar init values, fixed and dynamic characters, boxchar cleanup, boxed scalar allocatables and pointers, null allocatables, boxed arrays with default and non-default lower bounds, polymorphic arrays, stack versus heap choices on GPU, CUDA non-default allocator descriptors, derived types with default initialization, allocatable components, and finalization.

IR checks should verify init-region block arguments, allocation regions, cleanup regions, correct `omp.yield` versus `fir.yield`, `fir.shape_shift`, `fir.embox`/`fir.rebox`, deallocation/free operations, runtime derived-type calls, and absence of unnecessary mold loads after cleanup.
