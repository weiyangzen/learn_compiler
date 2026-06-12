# Research: sources/gcc/libstdc++-v3/testsuite/18_support/type_info/fundamental.cc

## Purpose
libstdc++/43622, others Exercises `std::type_info` and RTTI in a `run (target c++11` libstdc++ testsuite case.

## Important APIs/Data Structures
- Key standard/library entities exercised: `std::string`.
- Helper routines or named test entry points: `gen_type_info`.

## Control Flow
- The file organizes its checks around `gen_type_info()`.
- `main()` is the harness entry point and runs the helper checks in sequence.

## Dependencies
- Direct includes: `string`, `typeinfo`, `decimal/decimal`.
- Harness/build constraints: `dg-require-effective-target dfp`; `dg-require-effective-target rtti`.
- The library surface under test is `std::type_info` and RTTI, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `std::type_info` and RTTI.

## Risks
- The primary risk is silent standards-conformance drift: a small library or compiler change could violate the encoded contract without affecting broader smoke tests.

## Test/Build Signals
- Primary harness action: `run (target c++11`.
- Relevant DejaGNU directives: `dg-do run { target c++11`, `dg-require-effective-target dfp`, `dg-require-effective-target rtti`.
