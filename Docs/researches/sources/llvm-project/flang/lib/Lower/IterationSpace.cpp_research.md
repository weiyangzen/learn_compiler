# Research: sources/llvm-project/flang/lib/Lower/IterationSpace.cpp

## Purpose

`IterationSpace.cpp` maintains lowering-side state for implicit and explicit iteration spaces, especially FORALL-style contexts and array assignment analysis. It finds array bases referenced by expressions that intersect explicit iteration control variables, records left-hand and right-hand bases for assignments, tracks nested symbol levels, and provides debug dumping for iteration-space state.

## Important APIs/Data Structures

- `ArrayBaseFinder` is a local expression visitor that traverses `Fortran::evaluate` expression nodes and records array bases relevant to explicit iteration symbols.
- `ExplicitIterSpace::ArrayBases` is the stored variant-like base reference type used for symbols, array refs, and components.
- `ExplicitIterSpace` state touched here includes `symbolStack`, `lhsBases`, `rhsBases`, `loadBindings`, `ccLoopNest`, `innerArgs`, `outerLoop`, `counter`, and FORALL context accounting via `forallContextOpen`.
- Public methods implemented here include `leave`, `addSymbol`, `exprBase`, `endAssign`, `pushLevel`, `popLevel`, `conditionalCleanup`, `findArgPosition`, and `collectAllSymbols`.
- Debug operators are defined for `ImplicitIterSpace` and `ExplicitIterSpace`, plus `dump` methods for both.

## Control Flow

`ArrayBaseFinder` is initialized with the currently active control symbols. Its `find` overloads recursively traverse expression variants, designators, data refs, array refs, components, triplets, procedure refs, actual arguments, and conditionals. It records a base when it finds a ranked symbol, a ranked component with scalar base, or an array reference whose rank or subscripts intersect the active control variables.

`ExplicitIterSpace::exprBase` runs `ArrayBaseFinder` for an expression. If this is the first RHS collection for an assignment, it calls `endAssign`. For left-hand expressions, it records the final discovered base as the LHS and any earlier bases as RHS dependencies. For RHS expressions, it appends all discovered bases to the current RHS list.

`leave` pops one loop nest level, decrements the open FORALL context count, and calls `conditionalCleanup`. Cleanup only runs when the outermost context is closed; it finalizes the outermost statement context, clears cached bases, symbols, load bindings, loop data, and resets the counter.

`findArgPosition` checks whether a given `fir::ArrayLoadOp` matches the currently counted LHS base in `loadBindings`; it returns position zero for the matching LHS or no value when there is no LHS base.

## Dependencies

The file depends on `flang/Lower/IterationSpace.h`, `Fortran::evaluate` expression types, `AbstractConverter`-adjacent lowering symbol aliases, `symbolsIntersectSubscripts` from lower support utilities, LLVM debug streams, and FIR array load types referenced through the header.

## Integration Points

- Array assignment and FORALL lowering use `ExplicitIterSpace` to determine which arrays must be loaded, copied, or updated with explicit iteration control.
- The visitor relies on semantic expression structure built before lowering; it does not parse source text directly.
- `conditionalCleanup` integrates with statement-context finalization, so temporary cleanup is tied to iteration-space lifetime.
- Debug output participates in `LLVM_DEBUG` and `dump()` workflows for diagnosing lowering decisions.

## Risks

- `ArrayBaseFinder::find(CoarrayRef)` asserts false, so coarray references are not supported in this path.
- The traversal has many benign no-op overloads; missing a relevant expression node can cause an array base to be omitted and lead to incorrect assignment lowering.
- LHS handling assumes at least one detected base when bases are not empty and uses the last detected base as the true LHS; unusual expression structures could stress this ordering.
- Cleanup depends on balanced `pushLevel`/`popLevel` and FORALL enter/leave behavior elsewhere. Imbalance would leave stale state or clear state too early.
- `findArgPosition` asserts when a load binding does not correspond to the expected LHS, so binding population must stay consistent with `exprBase` discovery.

## Test/Build Signals

- Build signals come from compiling this file with the full lower support and evaluate expression headers.
- Useful tests should cover FORALL or explicit iteration array assignments, component arrays, array sections with subscripts referencing control variables, scalar LHS cases, nested symbol levels, and cleanup after leaving outermost contexts.
- Debug-oriented tests can inspect dumps in developer builds, but functional FIR lowering checks are more important.
- Coarray-in-FORALL or coarray array-base cases should be treated as unsupported unless the assert path is intentionally changed.
