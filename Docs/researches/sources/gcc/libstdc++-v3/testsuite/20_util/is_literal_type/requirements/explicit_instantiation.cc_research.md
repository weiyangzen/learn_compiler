# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_literal_type/requirements/explicit_instantiation.cc

## Purpose
This compile-only requirement test verifies that `is_literal_type` can be explicitly instantiated from `<type_traits>` alone, with no supporting headers. It exists to catch ABI or declaration regressions where the primary trait template stops being self-contained.

## Important APIs/Data Structures
- The file has no production API of its own; its effective interface is the set of trait instantiations and diagnostics forced during compilation.

## Control Flow
There is no runtime algorithm here; compilation itself is the execution path, and the file succeeds or fails based on trait instantiation and diagnostic matching.

## Dependencies
- Headers: `type_traits`.
- Build mode signals: `// { dg-additional-options "-Wno-deprecated-declarations" { target c++17 } }`; `// { dg-do compile { target c++11 } }`.
- Driver/configuration hooks: `// { dg-additional-options "-Wno-deprecated-declarations" { target c++17 } }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_literal_type`, so its outcome contributes to type-traits conformance coverage for that family.

## Risks
- These requirement tests are intentionally narrow: they catch declaration-shape regressions but cannot prove the trait returns the correct boolean result.

## Test/Build Signals
- `// { dg-additional-options "-Wno-deprecated-declarations" { target c++17 } }`
- `// { dg-do compile { target c++11 } }`
