# Research: sources/llvm-project/lld/ELF/CallGraphSort.cpp

## Purpose

This file computes profile-guided input-section order for the ELF linker using call graph profile data. It supports two algorithms: Call-Chain Clustering, also called C3/HFSort in the option surface, and Cache-Directed Sort from LLVM’s code-layout utilities.

## Important APIs/data structures

`Edge` records a predecessor index and edge weight. `Cluster` represents an ordered circular chain of input sections with `next`, `prev`, `size`, `weight`, `initialWeight`, and `bestPred`.

`CallGraphSort` owns `Ctx &ctx`, a vector of `Cluster`s, and a vector mapping cluster indices to `InputSectionBase` pointers. Its public `run` method returns `DenseMap<const InputSectionBase *, int>`.

Important helpers include `isNewDensityBad`, `getLeader` for union-find path halving, `mergeClusters`, `computeCacheDirectedSortOrder`, and the exported `elf::computeCallGraphProfileOrder`.

## Control flow

The `CallGraphSort` constructor reads `ctx.arg.callGraphProfile`, filters edges whose source and target are in different output sections, creates graph nodes for input sections, accumulates incoming weights, and records each target cluster’s strongest predecessor edge.

`CallGraphSort::run` sorts clusters by density, then processes them from highest density down. A cluster may merge into its best predecessor when the edge is significant, the predecessor is in another cluster, the combined cluster stays under 1 MiB, and density degradation is within the configured bound. Remaining non-empty clusters are then sorted by density and assigned negative-to-increasing order values. If `--print-symbol-order` is set, the function emits symbols from the ordered sections.

`computeCacheDirectedSortOrder` builds arrays of function sizes, execution counts, call counts, and approximate call offsets, then delegates layout to `codelayout::computeCacheDirectedLayout`. It converts the returned section indices into the same order-map contract.

`computeCallGraphProfileOrder` dispatches between CDSort and C3 based on `ctx.arg.callGraphProfileSort`.

## Dependencies

The file depends on `CallGraphSort.h`, `InputFiles.h`, `InputSection.h`, `Symbols.h`, LLVM filesystem support, and `llvm/Transforms/Utils/CodeLayout.h`. It uses `Ctx::arg.callGraphProfile`, `InputSectionBase::getOutputSection`, symbol lists from input files, and lld diagnostics for output-file errors.

## Integration points

The returned order map feeds ELF section ordering. Profile parsing and option selection happen outside this file; this file assumes `ctx.arg.callGraphProfile` already maps section pairs to weights. `--print-symbol-order` provides a user-visible diagnostic artifact using the computed C3 order.

## Risks

Edges between different output sections are ignored to preserve layout constraints, so profile data may be partially discarded. C3 uses heuristics for density, strongest predecessor, significance, and maximum cluster size; results are deterministic but not globally optimal. CDSort approximates call offsets as the middle of the source section because the profile lacks real offsets. Symbol-order printing scans symbols in each file and can miss aliases or produce multiple names for a section depending on symbol layout.

## Test/build signals

This source is compiled into `lldELF`. Useful tests include callgraph profile ordering, CDSort versus C3 dispatch, cross-output-section edge filtering, `--print-symbol-order`, zero-weight/self-edge behavior for CDSort, deterministic ordering, and integration with linker section-order options.
