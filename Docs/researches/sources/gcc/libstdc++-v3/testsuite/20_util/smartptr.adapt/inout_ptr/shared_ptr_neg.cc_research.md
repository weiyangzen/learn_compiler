# Research: sources/gcc/libstdc++-v3/testsuite/20_util/smartptr.adapt/inout_ptr/shared_ptr_neg.cc

## Purpose
Tests the C++23 `std::inout_ptr` adapter with smart pointers, emphasizing pointer rebinding, deleter interaction, and invalid uses. This is intentionally a rejection test, so preserving overload exclusion or deleted-operation diagnostics is the goal.

## Important APIs and Data Structures
Key APIs used: `std::shared_ptr<int>`, `std::shared_ptr<long>`, `std::inout_ptr`.

## Control Flow
Control flow is compile-time driven, with no substantial runtime harness beyond declarations and assertions. This is a negative compile test: the interesting path is that a forbidden call is formed and DejaGNU checks for the expected diagnostic rather than successful execution.

## Dependencies
Standard headers: `<memory>`.

## Integration Points
Connects smart pointer wrappers to C-style out-parameter conventions, which is the main integration surface these adapter tests are protecting.

## Risks
Diagnostic matching can be brittle if wording changes, although these files usually keep the checks broad enough to survive routine compiler message churn. Expected-failure annotations and targeted diagnostics encode compiler/library assumptions that may need adjustment when the implementation evolves.

## Test and Build Signals
DejaGNU directives: `// { dg-do compile { target c++23 } }`; `auto iop = std::inout_ptr(sp); // { dg-error "here" }`; `auto iop2 = std::inout_ptr(sp2, d); // { dg-error "here" }`; `// { dg-error "can not be used" "" { target *-*-* } 0 }`. This is an expected-failure compile test; the build is considered correct only if the specified bad construct is rejected.
