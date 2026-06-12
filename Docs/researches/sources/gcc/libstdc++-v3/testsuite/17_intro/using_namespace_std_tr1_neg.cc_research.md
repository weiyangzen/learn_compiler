# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/using_namespace_std_tr1_neg.cc

## Purpose
This negative compile test verifies that `std::tr1` is not exposed by the selected modern standard headers in C++11 mode unless the dedicated TR1 path is intentionally used.

## Important APIs/Data Structures
The file includes a large modern header set and then tries `using namespace std::tr1;` with an expected diagnostic. Parallel mode is explicitly skipped because it pulls TR1 bits.

## Control Flow
Compilation walks the include set and then checks that the namespace directive is rejected. The skip rule avoids a known false positive configuration.

## Dependencies
Dependencies are the broad header set and the dg skip/error directives.

## Integration Points
It protects namespace boundaries between the main standard library and historical TR1 components.

## Risks
Environment-specific because optional modes like parallel mode change inclusion behavior.

## Test/Build Signals
Negative compile signal: // { dg-do compile { target c++11 } }.
