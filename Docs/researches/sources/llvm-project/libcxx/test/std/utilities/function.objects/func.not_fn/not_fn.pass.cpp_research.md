# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.not_fn/not_fn.pass.cpp

## Purpose
Comprehensively tests classic `std::not_fn(F&&)`, including construction, return type, boolean negation semantics, forwarding, SFINAE, noexcept, and LWG2767 behavior.

## Important APIs/Data Structures
Important helpers include `EvilBool`, `ExplicitBool`, `NoExceptEvilBool`, callable types from `callable_types.h`, `type_id.h`, and test groups `constructor_tests`, `return_type_tests`, `other_callable_types_test`, `throws_in_constructor_test`, `call_operator_sfinae_test`, `call_operator_forwarding_test`, `call_operator_noexcept_test`, and `test_lwg2767`.

## Control Flow
`main` runs focused helper groups that construct not_fn wrappers from copyable, move-only, throwing, and noexcept callables; then each group checks calls through wrapper cv/ref categories and validates that `!` is applied exactly as specified.

## Dependencies
Direct includes are `<functional>`, `<type_traits>`, `<string>`, `<cassert>`, `"test_macros.h"`, `"type_id.h"`, `"callable_types.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
`not_fn` composes INVOKE, stored-callable lifetime management, forwarding references, boolean-testable semantics, and exception-spec propagation.

## Risks
Subtle regressions include double-negating, converting through `bool` when operator `!` should be used, over-constraining call operators, copying instead of moving stored callables, or wrong noexcept reporting.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03, c++11, c++14`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.
