# Research: sources/llvm-project/flang/include/flang/Lower/OpenACC.h

## Purpose
`OpenACC.h` declares the public lowering interface and utility hooks for Fortran OpenACC constructs and declarative/routine directives.

## Important APIs/Data Structures
- Suffix constants name generated declare action helpers for post-alloc, pre-dealloc, and post-dealloc handling.
- `privatizationRecipePrefix` names OpenACC privatization recipes.
- `genOpenACCConstruct`, `genOpenACCDeclarativeConstruct`, and `genOpenACCRoutineConstruct` are top-level lowering entry points.
- Declare action attachment helpers install allocation/deallocation hooks for symbols.
- Loop/collapse helpers track collapsed `DoConstruct`s and query OpenACC insertion context.

## Control Flow
OpenACC lowering dispatches parser constructs through `genOpenACCConstruct`, emits terminators where needed, and records collapsed loops so the PFT walker skips loops absorbed by directives. Context query functions inspect the builder insertion point to decide whether DO constructs should become `acc.loop`, whether early returns need ACC-specific handling, and whether a branch exits an ACC region.

## Dependencies
The header depends on MLIR OpenACC dialect classes, MLIR function/module/value declarations, FIR builder, parser OpenACC/do nodes, semantics routine info/context/symbols, lowering converter, statement context, symbol map, and PFT evaluations.

## Integration Points
It integrates parser-level OpenACC constructs with MLIR OpenACC dialect emission. The PFT walker uses collapsed-loop tracking. Allocation/deallocation lowering calls declare action hooks to maintain OpenACC data state.

## Risks
Region boundary handling is sensitive: cross-region branches must become ACC terminators/yields rather than invalid MLIR branches. Collapsed loop tracking must be cleared at appropriate times. Incorrect context detection can lower ordinary DO loops as ACC loops or miss required privatization.

## Test/Build Signals
Tests should cover OpenACC constructs, declarative declare actions, routine directives, collapse/tile interactions, early return/branch exits from regions, nested compute constructs, and loop privatization. Build failures often indicate OpenACC dialect API changes.
