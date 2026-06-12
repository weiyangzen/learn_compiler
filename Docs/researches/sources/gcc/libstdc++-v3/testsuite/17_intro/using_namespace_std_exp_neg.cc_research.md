# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/using_namespace_std_exp_neg.cc

## Purpose
This negative compile test verifies that `std::experimental` is not spuriously exposed as a namespace-name by the selected standard headers in C++11 mode.

## Important APIs/Data Structures
The file includes a broad standard-header set and then issues `using namespace std::experimental;` with an expected diagnostic.

## Control Flow
Compilation succeeds only if the compiler diagnoses the nonexistent namespace as expected. The broad include set ensures no header accidentally declares it.

## Dependencies
Dependencies are the included headers and the dg expected-error annotation.

## Integration Points
It guards namespace pollution and accidental exposure of experimental facilities outside their intended headers/modes.

## Risks
The test is purely structural and does not cover cases where experimental namespaces are intentionally present through specific headers.

## Test/Build Signals
Negative compile signal: // { dg-do compile { target c++11 } }.
