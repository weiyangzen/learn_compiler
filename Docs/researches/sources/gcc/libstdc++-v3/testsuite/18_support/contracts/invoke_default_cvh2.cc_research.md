# Research: sources/gcc/libstdc++-v3/testsuite/18_support/contracts/invoke_default_cvh2.cc

## Purpose
This runtime C++26 contracts test verifies that the default contract-violation handler is not invoked implicitly when a custom handler chooses not to delegate.

## Important APIs/Data Structures
Important elements are the custom `checking_buf` stream buffer, the overriding `handle_contract_violation`, and the same preconditioned `f(int)` function used to trigger a violation.

## Control Flow
The test redirects `std::cerr` to `checking_buf`, triggers a contract violation, restores the original buffer, and verifies that the buffer saw no writes because the default handler was never called.

## Dependencies
Dependencies are `<contracts>`, `<iostream>`, `<sstream>`, and the observe evaluation mode used by the dg options.

## Integration Points
It checks the negative side of the same contracts integration point as the sibling test: user handlers should fully control whether the default reporting path runs.

## Risks
As with all contracts tests, semantics are mode- and implementation-sensitive.

## Test/Build Signals
Run signal: // { dg-options "-fcontracts -fcontract-evaluation-semantic=observe" }; // { dg-do run { target c++26 } }.
