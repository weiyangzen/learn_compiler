# Research: sources/gcc/libstdc++-v3/testsuite/20_util/tuple/element_access/get_neg.cc

## Purpose
This compile-time conformance test in `sources/gcc/libstdc++-v3/testsuite/20_util/tuple/element_access/get_neg.cc` covers tuple element access by index or by type through the public libstdc++ interface.

## Important APIs/Data Structures
Key standard-library surfaces exercised here: `get`.
Scenario entry points are split across `test01`, `test02`, `test03`, which isolate specific assertions.
Direct header dependencies in the test source: `<tuple>`.

## Control Flow
The file organizes coverage around `test01`, `test02`, `test03` and invokes them from `main()` when execution is required.
This is partly a negative test: specific expressions are expected to be ill-formed and produce DejaGnu-matched diagnostics.

## Dependencies
Standard headers under direct test/use: `<tuple>`.
DejaGnu directives shape the environment: `// { dg-options "-fno-show-column" }`; `// { dg-do compile { target c++14 } }`; `std::get<0>(t);				// { dg-error "deleted" }`; `std::get<0>(const_cast<const test_type&>(t));	// { dg-error "deleted" }`; `std::get<0>(static_cast<test_type&&>(t));	// { dg-error "deleted" }`; `std::get<5>(t);				// { dg-error "deleted" }`; `std::get<5>(const_cast<const test_type&>(t));	// { dg-error "deleted" }`; `std::get<5>(static_cast<test_type&&>(t));	// { dg-error "deleted" }`; `std::get<1>(t);				// { dg-error "deleted" }`; `std::get<1>(const_cast<const test_type&>(t));	// { dg-error "deleted" }`; `std::get<1>(static_cast<test_type&&>(t));	// { dg-error "deleted" }`; `std::get<5>(t);				// { dg-error "deleted" }`; `std::get<5>(const_cast<const test_type&>(t));	// { dg-error "deleted" }`; `std::get<5>(static_cast<test_type&&>(t));	// { dg-error "deleted" }`; `std::get<5>(t);				// { dg-error "deleted" }`; `std::get<5>(const_cast<const test_type&>(t));	// { dg-error "deleted" }`; `std::get<5>(static_cast<test_type&&>(t));	// { dg-error "deleted" }`; `std::get<6>(t);				// { dg-error "deleted" }`; `std::get<6>(const_cast<const test_type&>(t));	// { dg-error "deleted" }`; `std::get<6>(static_cast<test_type&&>(t));	// { dg-error "deleted" }`; `// { dg-error "tuple index must be in range" "" { target *-*-* } 0 }`; `// { dg-prune-output "no type named 'type' in .*_Nth_type" }`; `// { dg-prune-output "pack index '.' is out of range" }`.

## Integration Points
The file exercises libstdc++ through public standard headers rather than private internals, so it validates the user-visible contract.
It integrates with the broader tuple protocol by instantiating reference elements, cv-qualified objects, or tuple-like access patterns that downstream generic code depends on.

## Risks
Because this file is compile-only, it proves signature, constraint, and diagnostic behavior more strongly than runtime state transitions.
Most tuple files cover one regression-sized instantiation, so adjacent overload sets or value-category combinations can still regress without this file noticing.
Negative diagnostics are matched coarsely by DejaGnu, which can miss subtle wording or source-location regressions if the failure still occurs.

## Test/Build Signals
Execution signal: this file is validated at compile time only.
Language/target gating: `// { dg-do compile { target c++14 } }`.
Additional testsuite signals: `// { dg-options "-fno-show-column" }`; `std::get<0>(t);				// { dg-error "deleted" }`; `std::get<0>(const_cast<const test_type&>(t));	// { dg-error "deleted" }`; `std::get<0>(static_cast<test_type&&>(t));	// { dg-error "deleted" }`; `std::get<5>(t);				// { dg-error "deleted" }`; `std::get<5>(const_cast<const test_type&>(t));	// { dg-error "deleted" }`; `std::get<5>(static_cast<test_type&&>(t));	// { dg-error "deleted" }`; `std::get<1>(t);				// { dg-error "deleted" }`; `std::get<1>(const_cast<const test_type&>(t));	// { dg-error "deleted" }`; `std::get<1>(static_cast<test_type&&>(t));	// { dg-error "deleted" }`; `std::get<5>(t);				// { dg-error "deleted" }`; `std::get<5>(const_cast<const test_type&>(t));	// { dg-error "deleted" }`; `std::get<5>(static_cast<test_type&&>(t));	// { dg-error "deleted" }`; `std::get<5>(t);				// { dg-error "deleted" }`; `std::get<5>(const_cast<const test_type&>(t));	// { dg-error "deleted" }`; `std::get<5>(static_cast<test_type&&>(t));	// { dg-error "deleted" }`; `std::get<6>(t);				// { dg-error "deleted" }`; `std::get<6>(const_cast<const test_type&>(t));	// { dg-error "deleted" }`; `std::get<6>(static_cast<test_type&&>(t));	// { dg-error "deleted" }`; `// { dg-error "tuple index must be in range" "" { target *-*-* } 0 }`; `// { dg-prune-output "no type named 'type' in .*_Nth_type" }`; `// { dg-prune-output "pack index '.' is out of range" }`.
