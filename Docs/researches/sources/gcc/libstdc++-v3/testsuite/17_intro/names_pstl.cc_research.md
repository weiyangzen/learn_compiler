# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/names_pstl.cc

## Purpose
This compile-only test extends the identifier-hygiene poisoning strategy to the Parallel STL path by including TBB first, then `names.cc`, then PSTL-facing headers.

## Important APIs/Data Structures
Important elements are the conditional TBB include, inclusion of `names.cc` for poison macros, and the final `<execution>`, `<algorithm>`, `<memory>`, and `<numeric>` headers that activate PSTL content.

## Control Flow
TBB is included before poisoning because it is external implementation code that legitimately uses ordinary names. After that, `names.cc` poisons identifiers and the PSTL-relevant headers are compiled under the stricter environment.

## Dependencies
Dependencies are `tbb_backend` availability, optional `<tbb/tbb.h>`, `names.cc`, PSTL headers, and the dg compile harness.

## Integration Points
It specifically protects the libstdc++ PSTL integration layer from introducing non-reserved identifiers into public headers while allowing the external TBB dependency to remain unpoisoned.

## Risks
The test is gated on TBB backend availability, so some environments will not exercise the full path.

## Test/Build Signals
Compile-only signal: // { dg-do compile { target c++17 } }; // { dg-require-effective-target tbb_backend }; // { dg-add-options no_pch }.
