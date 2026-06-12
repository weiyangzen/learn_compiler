# Research: sources/gcc/libstdc++-v3/testsuite/30_threads/headers/thread/std_c++0x_neg.cc

## Purpose
This libstdc++ testsuite file targets `headers` and checks its header surface. The purpose is to preserve a required compile-time failure mode and make sure the implementation rejects unsupported usage for the documented reason.

## Important APIs/Data Structures
The most visible APIs and data structures are `headers`.

## Control Flow
Control flow is intentionally minimal because this is a `compile { target c++98_only }` test; construction, overload resolution, or the presence of required declarations is enough to validate the property under test. Expected diagnostics are embedded with `dg-error`, so continued failure with the right message family is part of the test contract.

## Dependencies
Direct dependencies are the headers `<thread>`. Build-time gating comes from directives such as `// { dg-options "-std=gnu++98" }`, `// { dg-require-gthreads "" }`, `// { dg-error "ISO C.. 2011" "" { target *-*-* } 32 }`, which tie the file to a specific language mode, thread backend, OS family, or expected diagnostic contract.

## Integration Points
The file integrates into the `libstdc++-v3/testsuite/30_threads` subtree as one narrow probe for `headers`. Header tests sit on the exported surface of the library: they verify that declarations, feature-test macros, and namespace-level synopsis items are visible in the right standard modes.

## Risks
Negative compile tests are sensitive to diagnostic drift: unrelated template errors can accidentally satisfy DejaGNU, while message wording changes can break a valid implementation. Header and feature-macro tests will fail if declarations move behind the wrong standard-version guard or if synopsis updates are applied inconsistently across headers and `<version>`.

## Test/Build Signals
DejaGNU marks this as a `compile { target c++98_only }` test with target filters `c++98_only, *-*-*` and 4 directive line(s) controlling expectations. The strongest local signals are 0 compile-time assertion(s), and embedded diagnostic expectations. Successful coverage therefore depends primarily on the selected standard mode, thread backend availability, and the specific synchronization or shared-state path being exercised.
