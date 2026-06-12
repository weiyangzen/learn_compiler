# Research: sources/gcc/libstdc++-v3/testsuite/20_util/is_nothrow_swappable/value_ext.cc

## Purpose
This extension-oriented test reuses the `is_nothrow_swappable` value matrix while swapping in libstdc++ internal helpers or extension traits. Its job is to prove that the non-standard implementation entry points remain behaviorally aligned with the public trait tests.

## Important APIs/Data Structures
- Preprocessor control points: `test_std_is_nothrow_swappable_ext`.

## Control Flow
The translation unit sets up helper aliases or macros and then textually includes `./value.h`, so the real assertion matrix is delegated to a shared sibling file after this file selects the variant to test.

## Dependencies
- Headers: `./value.h`.
- Build mode signals: `// { dg-do compile { target c++11 } }`.
- Driver/configuration hooks: `// { dg-skip-if "skip if __STRICT_ANSI__ defined" { *-*-* } { "-std=c++??" } }`.

## Integration Points
- This file integrates with the libstdc++ testsuite as one translation unit under `20_util/is_nothrow_swappable`, so its outcome contributes to type-traits conformance coverage for that family.
- It is deliberately coupled to a sibling shared source file, so changes to the included value matrix affect multiple front-end test variants at once.

## Risks
- The assertion matrix is selective, so new language rules or compiler builtins can still regress on uncovered type combinations even if this file keeps passing.

## Test/Build Signals
- `// { dg-do compile { target c++11 } }`
- `// { dg-skip-if "skip if __STRICT_ANSI__ defined" { *-*-* } { "-std=c++??" } }`
