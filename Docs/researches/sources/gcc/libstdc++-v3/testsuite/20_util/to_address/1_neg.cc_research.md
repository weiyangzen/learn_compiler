# Research: sources/gcc/libstdc++-v3/testsuite/20_util/to_address/1_neg.cc

## Purpose
Negative test ensuring `std::to_address` rejects pointer-like types whose `element_type` is a function type.

## Important APIs/data structures
- Custom pointer-like `P` with `using element_type = void();`.
- `std::to_address`.
- DejaGnu global `dg-error "must not be a function pointer"` expectation.

## Control flow
- `test01()` constructs `P` and calls `std::to_address(p)`.
- Compilation is expected to fail at that use site because the resulting pointer category would be a function pointer.

## Dependencies
- Public header: `<memory>`.
- DejaGnu compile-fail infrastructure.

## Integration points
- Covers a specification guardrail absent from the positive `1.cc` cases.
- Helps ensure libstdc++ constrains `to_address` in the same way as the standard wording.

## Risks
- Diagnostic text is implementation-specific enough that this test may need maintenance if wording changes.
- It exercises only the `element_type` path, not alternate ways a function-pointer result might emerge.

## Test/build signals
- `// { dg-do compile { target c++20 } }`.
- Expected result is compilation failure with the named diagnostic.
