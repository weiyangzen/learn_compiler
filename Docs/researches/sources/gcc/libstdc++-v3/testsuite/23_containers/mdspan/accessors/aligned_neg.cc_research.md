# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/accessors/aligned_neg.cc

## Purpose
This test targets `sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/accessors/aligned_neg.cc` within the libstdc++ testsuite. It focuses on negative or expected-failure coverage, compile-only coverage, mdspan accessor constraints. The expected result is a diagnostic, so successful coverage means the compiler rejects the construct for the intended reason.

## Important APIs/Data Structures
Primary library surface: std::aligned_accessor. Relevant local types and aliases include Abstract, Derived. Key declarations under test include std::aligned_accessor<uint32_t, 0> a; // { dg-error "required from here" }, std::aligned_accessor<uint32_t, 7> b; // { dg-error "required from here" }, std::aligned_accessor<uint32_t, size_t(-1)> c; // { dg-error "required from here" }, std::aligned_accessor<uint32_t, 2> d; // { dg-error "required from here" }, std::aligned_accessor<int[2], 32> e; // { dg-error "required from here" }, std::aligned_accessor<Derived, alignof(int)> f_ok, std::aligned_accessor<Abstract, alignof(int)> f_err; // { dg-error "required from here" }.

## Control Flow
Negative tests have no runtime path; they intentionally instantiate or call the problematic API so the compiler emits the annotated diagnostic.

## Dependencies
Direct headers: mdspan, cstdint. Harness directives constrain execution via // { dg-do compile { target c++26 } }; // { dg-prune-output "ByteAlignment must be a power of two" }; // { dg-prune-output "ElementType must not be an array type" }; // { dg-prune-output "ElementType must not be an abstract" }; // { dg-prune-output "static assertion failed" } // no message for alignment being too small.

## Integration Points
The file integrates with the `mdspan` accessor layer, specifically the contract enforced by `default_accessor` or `aligned_accessor` instantiation and debug checks.

## Risks
Diagnostic matching is a maintenance risk because wording can drift even when the semantic rejection remains correct; the prune directives reduce but do not eliminate that fragility. The accessor negative tests mainly guard constraint enforcement; they do not verify broader mdspan layout/access semantics.

## Test/Build Signals
DejaGnu directives present: // { dg-do compile { target c++26 } }; // { dg-prune-output "ByteAlignment must be a power of two" }; // { dg-prune-output "ElementType must not be an array type" }; // { dg-prune-output "ElementType must not be an abstract" }; // { dg-prune-output "static assertion failed" } // no message for alignment being too small. A pass is determined at compile time; link/run behavior is intentionally outside the file's scope. For negative tests, the expected signal is the presence of the annotated compile-time error and absence of unrelated hard failures. Language mode requirements include c++26.
