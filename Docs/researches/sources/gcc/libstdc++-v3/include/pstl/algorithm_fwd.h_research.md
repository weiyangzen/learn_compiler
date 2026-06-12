# Research: sources/gcc/libstdc++-v3/include/pstl/algorithm_fwd.h

## Purpose
This header is the forward-declaration index for the PSTL internal algorithm layer. It declares the “brick” and “pattern” building blocks that later implementation headers define for vectorized, serial, and parallel execution-policy-driven algorithms.

## Important APIs/Data Structures
- Namespace layout:
  - `__pstl`
  - `__pstl::__internal`
- Declaration families:
  - `__brick_*`: low-level kernels for serial/vectorized work on contiguous subranges
  - `__pattern_*`: higher-level execution-policy-aware orchestrators
- Covered algorithm groups include:
  - search/find/equal/mismatch
  - walk/transform-style traversal helpers
  - copy/move/fill/generate/remove
  - unique/partition/reverse/rotate
  - sort/stable_sort/partial_sort/nth_element
  - merge and set operations
  - heap checks and min/minmax operations
- Tag-based overloads distinguish general tags from `__parallel_tag<_IsVector>`.

## Control Flow
There is no implementation logic here, but the declaration pattern reveals the intended pipeline:
1. Public PSTL algorithms lower into `__pattern_*` functions based on execution policy.
2. Pattern functions decompose work into one or more `__brick_*` kernels.
3. Vectorization and parallelism are encoded in tag types rather than in user-visible API signatures.

## Dependencies
- `<iterator>`, `<type_traits>`, and `<utility>`.
- Relies on tag types such as `__parallel_tag<_IsVector>` declared elsewhere in the PSTL implementation.
- The declared algorithms assume later implementation files and execution-policy glue not present in this header.

## Integration Points
- Central declaration hub for the PSTL implementation subtree.
- Helps break circular include dependencies by letting implementation headers share a single prototype catalog.
- Maps standard algorithm names to PSTL internal execution layers.

## Risks
- This file is large and declaration-dense; signature drift between declarations and definitions elsewhere would cause hard-to-diagnose errors.
- Internal namespace APIs are extensive and template-heavy, so compilation costs and error verbosity can be high.
- Because it is declaration-only, readers can infer behavior shape but not exception guarantees or precise algorithmic choices beyond naming conventions.

## Test/Build Signals
- Build health depends on every definition matching these prototypes exactly.
- Changes here should trigger wide PSTL compile coverage because many implementation units depend on the declarations.
- A strong signal from the file is architectural: PSTL separates policy orchestration (`__pattern_*`) from leaf kernels (`__brick_*`), including explicit parallel/vector overload sets.
