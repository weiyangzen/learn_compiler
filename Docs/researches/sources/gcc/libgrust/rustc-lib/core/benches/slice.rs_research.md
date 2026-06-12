# Research: sources/gcc/libgrust/rustc-lib/core/benches/slice.rs

## Purpose
Slice-oriented benchmark set covering binary search on different cache-sized vectors and repeated `rotate_right` operations across element types and widths.

## Important APIs/Data Structures
Defines `Cache`, helper `binary_search`, macro `rotate!`, and a small `Rgb` struct, then instantiates several `#[bench]` functions.

## Control Flow
Binary-search benches build sorted vectors sized for L1, L2, or L3-ish footprints and probe them with an LCG-driven index stream; rotate benches repeatedly rotate vectors by every possible shift and black-box the first element.

## Dependencies
Depends on the unstable test harness, `Vec`, and slice APIs like `binary_search` and `rotate_right`.

## Integration Points
Integrates into `corebenches` as performance coverage for slice algorithms and element-move behavior.

## Risks
The cache labels are rough approximations rather than guaranteed hardware mappings, and rotate benches mix algorithm cost with cloning/move cost for different element shapes.

## Test/Build Signals
Build signals are the generated and handwritten `#[bench]` functions plus use of deterministic workloads.
