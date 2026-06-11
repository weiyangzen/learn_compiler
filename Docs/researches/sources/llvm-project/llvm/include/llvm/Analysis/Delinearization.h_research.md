# Research: sources/llvm-project/llvm/include/llvm/Analysis/Delinearization.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/Delinearization.h`
- Purpose: public interface for recovering multidimensional subscripts/sizes from linearized address expressions, mainly via `ScalarEvolution` over GEP-derived access functions.
- Important symbols: `collectParametricTerms`, `findArrayDimensions`, `computeAccessFunctions`, `delinearize`, fixed-size variants `findFixedSizeArrayDimensions` / `delinearizeFixedSizeArray`, result checker `validateDelinearizationResult`, and GEP helper `getIndexExpressionsFromGEP`.
- Dependencies: `ScalarEvolution`, `SCEV`, `GetElementPtrInst`, pass-manager printer plumbing via `DelinearizationPrinterPass`.
- Integration role: used by dependence/memory analyses that need array-shape recovery independent of source element types; comments explicitly position fixed-size mode as a future replacement for `getIndexExpressionsFromGEP`.
- Risks/study notes: this header is declaration-heavy; the algorithm is documented in detail here, including the 3-step parametric-size process and the assumption that common shape can be derived from shared step terms. Study the example because it encodes the intended semantics and corner cases around unknown outer dimensions.
