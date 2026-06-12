# Research: sources/gcc/libstdc++-v3/testsuite/20_util/make_unsigned/requirements/typedefs_neg.cc

## Purpose
This negative compile test ensures `std::make_unsigned` stays ill-formed for unsupported categories such as `bool` and class types, and that the failure surfaces during substitution.

## Important APIs/data structures
Primary library surface: `std::make_unsigned`. Local scaffolding types: `pod_class`. Named helper/test functions: `test01`. Local aliases and typedef names: `make_unsigned`, `type`. Headers in play: `<type_traits>`.

## Control flow
Control flow is intentionally shallow: the file relies on compile-time name lookup, trait instantiation, and `static_assert` to pass or fail the build.

## Dependencies
The direct header dependencies are `<type_traits>`.

## Integration points
These files integrate the transformation traits with enum underlying types, implementation-defined character widths, cv propagation, and GCC extension integer types. The negative and warning directives integrate the source with DejaGnu diagnostics, so the exact failure mode matters, not just whether compilation succeeds.

## Risks
These transformations are sensitive to implementation-defined widths and extension types, so ABI or target-specific changes can break mappings without affecting more common integer cases. Negative tests also risk becoming over-permissive: if SFINAE or constraints loosen unintentionally, these files will start compiling and expose missing diagnostics.

## Test/build signals
DejaGnu directives: `// { dg-do compile { target c++11 } }`, `using T1 = make_unsigned<bool>::type; // { dg-error "incomplete" }`, `using T2 = make_unsigned<const bool>::type; // { dg-error "incomplete" }`, `using T3 = make_unsigned<volatile bool>::type; // { dg-error "incomplete" }`, `using T4 = make_unsigned<const volatile bool>::type; // { dg-error "incomplete" }`, `using T5 = make_unsigned<pod_class>::type; // { dg-error "here" }`, and 4 more. This is a compile-only testsuite case, so success is defined by template instantiation, accepted diagnostics, and sometimes warning or assembler expectations. Expected hard errors are part of the pass condition.
