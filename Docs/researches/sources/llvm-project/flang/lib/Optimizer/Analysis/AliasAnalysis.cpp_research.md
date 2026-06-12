# Research: sources/llvm-project/flang/lib/Optimizer/Analysis/AliasAnalysis.cpp

## Purpose

This file implements FIR alias and mod/ref analysis with Fortran-specific memory semantics. It classifies memory sources as allocations, globals, dummy arguments, host-associated entities, indirect values, or unknown values, then uses attributes such as TARGET, POINTER, INTENT(IN), and Cray pointer state to answer alias queries and operation memory-effect queries.

## Important APIs/Data Structures

- `fir::AliasAnalysis::Source` records origin, source kind, MLIR type, attributes, approximate-source state, access path, and internal-procedure capture state.
- `Source::AccessPath` stores component, pointer-dereference, and allocatable-dereference steps.
- `AliasAnalysis::alias(Value, Value)` and `alias(Source, Source, Value, Value)` produce MLIR `AliasResult`.
- `AliasAnalysis::getSource` walks backward through FIR, HLFIR, CUF, OpenACC, OpenMP, and region-branch operations to classify a value.
- `getModRef`, `getCallModRef`, and region overloads answer memory effect questions.
- Helpers include `symbolMayHaveTargetAttr`, `isCallToFortranUserProcedure`, `getNearestSymbolTable`, `pathsDivergeAtComponent`, and `mergeRegionBranchPredecessorSources`.

## Control Flow

Alias queries first get sources for both values, short-circuit identical values and zero-offset views to `MustAlias`, then apply type-based descriptor/data disambiguation. Indirect or unknown paths are conservative. Same-origin sources can be `MustAlias` unless either side is approximate; approximate same-origin paths may still be disjoint when named components diverge. Distinct sources are checked against Fortran TARGET/POINTER rules, host association, Cray pointers when enabled, dummy-argument rules, pointer dummy arguments, and global identity.

`getSource` is a backward dataflow walk. It traces through declares, object-view ops, box loads, `hlfir.associate`, `hlfir.as_expr`, `fir.pack_array`, OpenACC data mapping, OpenMP target/private block arguments, region-branch predecessor values, globals, device addresses, dummy block arguments, and allocation effects. Along the way it accumulates variable attributes, records component paths, follows box data when appropriate, and marks imprecision when offsets or merges prevent exact tracking.

Mod/ref analysis has a special path for Fortran user calls and Fortran user variables. It can return `NoModRef` when a call cannot indirectly access a variable and the variable is not passed by aliasing reference. Otherwise it merges MLIR memory effects, recursive effects, and FIR alias results.

## Dependencies

The implementation depends on FIR, CUF, HLFIR, OpenACC, OpenMP, MLIR alias and memory effect interfaces, region branch interfaces, symbol tables, FIR internal name utilities, and LLVM debug/command-line support. The `unsafe-cray-pointers` command-line option controls conservative Cray pointer behavior.

## Integration Points

This is the analysis layer consumed by FIR/HLFIR optimizations, code motion, dead-store/load reasoning, and transformations that ask MLIR alias or mod/ref questions. It also informs TBAA-like decisions indirectly by classifying memory origins and access paths. OpenMP/OpenACC lowering integration matters because mapped/private block arguments must be traced to the right host or private source.

## Risks

The analysis is intentionally conservative in many cases, but missed imprecision can become a wrong `NoAlias` or `NoModRef`. High-risk areas include pointer/allocatable component dereferences, approximate access paths, region-branch source merging, OpenACC host/device alias modeling, host association through internal procedures, and dummy argument TARGET/POINTER rules. `isRecordWithPointerComponent` currently treats any record element as risky rather than proving pointer components precisely. Several comments note TODOs around function scopes, generated temporaries, and more exact component membership.

## Test/Build Signals

Important tests include FIR alias-analysis lit tests for TARGET/POINTER, dummy arguments, host association, globals, descriptor vs data addresses, component disjointness, pointer and allocatable components, region branches, OpenMP target/private mappings, OpenACC data mappings, and `getModRef` around calls. Build signals are compile/link coverage in `FIRAnalysis` and downstream optimization tests sensitive to alias precision.
