# Research: sources/gcc/libstdc++-v3/testsuite/tr2/direct_bases/value.cc

## Purpose
This runtime test validates `std::tr2::direct_bases<T>::type` for a class with no bases, a class with one virtual base, and a class with two distinct direct bases. It checks both compile-time typelist structure and runtime type identity assumptions.

## Important APIs/Data Structures
- `std::tr2::direct_bases<T>::type` is the feature under test.
- The typelist API used here is `empty`, `first::type`, and `rest::type`.
- Local hierarchy `A`, `B1`, `B2`, `C` provides the direct-base scenarios.
- `typeid` and `std::logic_error` backstop the `static_assert` checks with runtime sanity checks.

## Control Flow
- `test()` runs three blocks.
- Block 1 checks that `A` has an empty direct-base typelist.
- Block 2 computes `direct_bases` for `B1` and `B2`, verifies their typelists match, and confirms each has exactly one base.
- Block 3 computes `direct_bases<C>`, verifies the list is non-empty, extracts two entries, and confirms they differ.
- `main()` only calls `test()`.

## Dependencies
- Includes `<tr2/type_traits>` for `direct_bases`.
- Includes `<typeinfo>` for `typeid`.
- Includes `<stdexcept>` for `std::logic_error`.

## Integration Points
- Lives in the libstdc++ TR2 testsuite and relies on the experimental typelist representation exposed by `<tr2/type_traits>`.
- Uses DejaGNU directives for a C++11 runtime test and requires RTTI via `dg-require-effective-target rtti`.

## Risks
- The test assumes typelist equality can be checked meaningfully via `typeid`, which is only a sanity check and depends on RTTI being enabled.
- It verifies shape and element identity, but not ordering guarantees beyond the two-base case used here.

## Test/Build Signals
- `dg-do run { target c++11 }` marks it as a runtime test.
- `static_assert` failures indicate compile-time regression in the typelist interface.
- Thrown `std::logic_error` indicates runtime mismatch in the generated base-list types.
