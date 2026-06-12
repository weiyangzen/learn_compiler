# Research: sources/gcc/libstdc++-v3/testsuite/18_support/contracts/invoke_default_cvh.cc

## Purpose
This runtime C++26 contracts test checks that a user-defined `handle_contract_violation` can explicitly delegate to the default violation handler and still observe the callback path.

## Important APIs/Data Structures
Important APIs are `<contracts>`, `std::contracts::contract_violation`, `invoke_default_contract_violation_handler`, the custom `handle_contract_violation`, and the precondition-decorated `f(int) pre (i>10)`.

## Control Flow
Calling `f(0)` violates the precondition, which dispatches to `handle_contract_violation`. That function calls the default handler and records that it was invoked. `main()` then verifies the custom handler ran, while dg output checks the emitted violation message.

## Dependencies
Dependencies are experimental contracts support, observe evaluation semantics, and `<testsuite_hooks.h>`.

## Integration Points
It probes the integration point between the library-provided default contract-violation handler and a user override.

## Risks
Contracts support is still evolving and highly compiler-mode sensitive.

## Test/Build Signals
Run signal plus expected stderr output: // { dg-options "-fcontracts -fcontract-evaluation-semantic=observe" }; // { dg-do run { target c++26 } }; // { dg-output "contract violation in function void f.int. at .*(\n|\r\n|\r)" }.
