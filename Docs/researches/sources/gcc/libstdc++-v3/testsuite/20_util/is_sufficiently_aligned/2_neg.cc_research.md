# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_sufficiently_aligned/2_neg.cc

## Purpose
This negative compile test verifies that `std::is_sufficiently_aligned` rejects unsupported alignment values at compile time. It ensures the library enforces its alignment preconditions with a hard diagnostic.

## Important APIs/Data Structures
- Primary trait/API surface: `std::is_sufficiently_aligned`.

## Control Flow
There is no runtime algorithm here; compilation itself is the execution path, and the file succeeds or fails based on trait instantiation and diagnostic matching. Expected diagnostics are part of the control flow: DejaGNU comments mark the exact expressions that must trigger errors, warnings, or must not produce a follow-on diagnostic.

## Dependencies
- Headers: `memory`.
- Build mode signals: `// { dg-do compile { target c++26 } }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_sufficiently_aligned`, so its outcome contributes to type-traits conformance coverage for that family.
- The file also acts as a standard-version integration gate, because it only participates when the compiler advertises the relevant C++20, C++23, or C++26 surface area.

## Risks
- The file is gated on relatively new standard features or experimental flags, so failures can reflect frontend support gaps rather than a library-only bug.

## Test/Build Signals
- `// { dg-do compile { target c++26 } }`
- `(void)std::is_sufficiently_aligned<5>(ptr); // { dg-error "here" }`
- `(void)std::is_sufficiently_aligned<7>(ptr); // { dg-error "here" }`
- `// { dg-error "static assertion failed" "" { target *-*-* } 0 }`
