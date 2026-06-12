# Research: sources/llvm-project/flang/lib/Optimizer/OpenMP/MapInfoFinalization.cpp

## Purpose

`MapInfoFinalization.cpp` implements an OpenMP FIR/HLFIR preprocessing pass that finalizes `omp.map.info` operations after lowering. Its main job is to expand descriptor-based Fortran mappings into descriptor, base-address, member, and attach maps so later OpenMP lowering and runtime calls have explicit mapping information.

## Important APIs and Data Structures

- `MapInfoFinalizationPass` is the generated pass implementation.
- `ParentAndPlacement` records a parent `MapInfoOp` and a member index inside that parent.
- Pass state includes `localBoxAllocas`, `deferrableDesc`, and `expandedBaseAddr`.
- Descriptor helpers include `getDescriptorFromBoxMap()`, `genBaseAddrMap()`, `genImplicitAttachMap()`, `genRefPtrMap()`, `genRefPteeMap()`, `genRefPtrPteeOrDefaultMap()`, and `genDescriptorMaps()`.
- Member helpers include `findMemberByIndexPath()`, `mappedIndexPathExists()`, `appendMemberMapIfNew()`, `adjustMemberIndices()`, `addImplicitMembersToTarget()`, and `insertIntoMapClauseInterface()`.
- Special handling covers `unified_shared_memory`, `type(C_PTR)`, `has_device_addr`, `use_device_addr`, `use_device_ptr`, declare mappers, and descriptor deferral for older OpenMP behavior.

## Control Flow

The pass runs at module scope but processes each `func.func` and `omp.declare_mapper` separately, clearing per-function caches. It first canonicalizes parent/member maps onto target block arguments. It then discovers record members with allocatable components used in target regions and appends implicit member maps. Under `unified_shared_memory`, it may expand `type(C_PTR)` records to expose the `__address` field. Next it walks descriptor maps, creates base-address and attach maps according to map flags such as `ref_ptr`, `ref_ptee`, and attach modifiers, and rewrites users. Finally it removes or promotes deferrable top-level descriptors for enter/exit/update-like directives and re-adds implicit members to keep operand lists and region arguments consistent.

## Dependencies

The file depends on FIR builders, directive utilities, HLFIR tools, FIR descriptor/type helpers, OpenMP dialect interfaces, MLIR symbol tables, slice analysis, function ops, module attributes, and LLVM bitmask/string/set utilities.

## Integration Points

`createOpenMPFIRPassPipeline()` runs this after `MapsForPrivatizedSymbolsPass` and `AutomapToTargetDataPass`, because both can create new map infos. The transformed maps feed OpenMP target, target data, target enter/exit/update, declare mapper, and later OpenMP-to-LLVM lowering.

## Risks

This pass mutates both `MapInfoOp` graphs and owning target operands/block arguments, so stale member indices or duplicate maps can corrupt region argument ordering. Descriptor deferral is sensitive to OpenMP version semantics and dummy-argument descriptors. The single-user assumptions in `verifyUsesConstraint()` limit future sharing of map infos. USM and `close` flag adjustments can affect device memory placement. Optional descriptors require guarded stores to avoid invalid memory access.

## Test and Build Signals

Build signals include successful OpenMP transform compilation and generated pass registration. Tests should cover allocatable/pointer descriptors, assumed-shape dummy arguments, derived-type member mappings, nested allocatable members, declare mappers, `ref_ptr`/`ref_ptee`/`ref_ptr_ptee`, attach modifiers, `has_device_addr`, `use_device_addr`, `use_device_ptr`, `target enter/exit/update`, USM `close` behavior, `type(C_PTR)`, optional arguments, and absence of duplicate member index paths.
