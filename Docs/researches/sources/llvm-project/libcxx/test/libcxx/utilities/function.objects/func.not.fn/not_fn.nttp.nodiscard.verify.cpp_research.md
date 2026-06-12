# Research: sources/llvm-project/libcxx/test/libcxx/utilities/function.objects/func.not.fn/not_fn.nttp.nodiscard.verify.cpp

## Purpose

This verify test checks libc++'s extension that the C++26 `std::not_fn<NTTP>()` factory and the resulting negating wrapper's call operator are marked `[[nodiscard]]`.

## Important APIs/Data Structures

The test uses `using F = std::true_type`, discards `std::not_fn<F{}>()`, then stores the wrapper in `negated` and discards `negated()`. Both statements are annotated with expected nodiscard warnings.

## Control Flow

The file has one function, `test()`, containing the two diagnostic-triggering statements. It is compile-time verify coverage, not a runtime test.

## Dependencies

The file includes `<functional>` and `<type_traits>`. It is unsupported from C++03 through C++23, matching C++26-only NTTP support.

## Integration Points

This test validates attributes on both the factory overload and the generated wrapper call operator. It protects libc++ diagnostic behavior for ignored logical-negation adapters.

## Risks

Either the factory or wrapper operator can lose `[[nodiscard]]` independently. Expected warning text is compiler-dependent, and verify success assumes the compiler emits the standard ignored-nodiscard wording.

## Test/Build Signals

Passing verify output contains two expected warnings: one for ignoring the factory result and one for ignoring the wrapper invocation result. Missing either warning indicates lost attribute coverage.
