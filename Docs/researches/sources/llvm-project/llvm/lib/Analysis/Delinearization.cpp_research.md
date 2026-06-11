# Research: sources/llvm-project/llvm/lib/Analysis/Delinearization.cpp

Source group: `group-006252-77ffdf067254`
Grouped report: `Docs/researches/groups/group-006252-77ffdf067254_research.md`

## `sources/llvm-project/llvm/lib/Analysis/Delinearization.cpp`
- Purpose: reconstructs multidimensional subscripts/sizes from linearized SCEV access functions, mainly for loop/load-store analysis.
- Key symbols:
  - `collectParametricTerms`, `findArrayDimensions`, `computeAccessFunctions`, `delinearize`.
  - Fixed-size fallback: `findFixedSizeArrayDimensions` and `delinearizeFixedSizeArray`.
  - Safety helpers: `validateDelinearizationResult`, `getIndexExpressionsFromGEP`.
- Dependencies/integration:
  - Built entirely on `ScalarEvolution`, `SCEVDivision`, `LoopInfo`, IR GEP/type inspection.
  - Used by consumers like dependence analysis to avoid less precise MIV reasoning.
- Important behavior/configuration:
  - Hidden flag `-delinearize-use-fixed-size-array-heuristic` enables a fallback when parametric delinearization fails.
  - Parametric mode mines stride terms and multiplicative unknowns; fixed-size mode assumes constant affine steps and reconstructs dimension lengths by divisibility.
  - Validation checks non-negativity, subscript bounds, and injective offset reconstruction without signed overflow.
- Risks/study notes:
  - Fixed-size heuristic is explicitly lossy for cases like `B[i][2*j][k]`; recovered dimensions can be “plausible” but wrong.
  - Many paths require affine `SCEVAddRecExpr`; non-affine or undef-containing terms are rejected conservatively.
  - `getIndexExpressionsFromGEP` only handles nested array types and special-cases a dropped leading zero index.
