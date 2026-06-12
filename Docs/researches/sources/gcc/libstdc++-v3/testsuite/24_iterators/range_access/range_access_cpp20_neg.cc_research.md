# Research: sources/gcc/libstdc++-v3/testsuite/24_iterators/range_access/range_access_cpp20_neg.cc

## Purpose
This libstdc++ testsuite file targets `range_access` and exercises its negative/debug failure path.

## Important APIs/Data Structures
The most visible APIs and data structures are `ssize`. Locally defined entry points are `test01`, `test02`, `test03`. Helper types include `C`, `S`, usually small sentinels, wrappers, or probe classes used to force a particular iterator category or ADL path.

## Control Flow
Control flow is intentionally minimal because this is a `compile { target c++20 }` test; entering the helper function bodies or constructing the probe objects is sufficient to validate the property under test. Expected compiler diagnostics are embedded with `dg-error`, so the negative path is deliberate and must continue to fail for the documented reason.

## Dependencies
Direct dependencies are the headers `<iterator>`. Build-time gating comes from directives such as `std::ssize(c); // { dg-error "no matching function" }`, `// { dg-error "discards qualifiers" "" { target *-*-* } 0 }`, `// { dg-error "incomplete type .*make_signed.*bool" "" { target *-*-* } 0 }`, `// { dg-error "incomplete type .*make_signed.*S" "" { target *-*-* } 0 }`, which bind the test to a language mode, hosted/debug configuration, or expected diagnostic/output contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/24_iterators` subtree as one narrow probe for `range_access`. Its coverage sits at the boundary between iterator types and generic algorithm helpers, so failures here usually indicate breakage in customization point dispatch, trait deduction, or iterator arithmetic used by wider ranges code.

## Risks
A false positive here would usually mean debug assertions or hard-error diagnostics stopped triggering, which would hide misuse of invalid iterators or unsupported overloads. Negative compile tests must keep matching the intended failure mode closely enough that unrelated diagnostics do not accidentally satisfy DejaGNU.

## Test/Build Signals
DejaGNU marks this as a `compile { target c++20 }` test with target filters `c++20, *-*-*` and 7 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s), and embedded diagnostic expectations. Successful build coverage therefore depends more on compiler mode and iterator trait behavior than on standalone executable complexity.
