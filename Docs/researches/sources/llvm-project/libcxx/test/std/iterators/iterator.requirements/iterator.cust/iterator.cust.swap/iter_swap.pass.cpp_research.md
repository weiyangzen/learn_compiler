# Research: sources/llvm-project/libcxx/test/std/iterators/iterator.requirements/iterator.cust/iterator.cust.swap/iter_swap.pass.cpp

## Purpose
This runtime and constexpr conformance test covers iter_swap customization for
std::ranges::iter_swap customization point. This test exercises the ranges iterator swap
customization point, covering ADL iter_swap, ranges::swap on dereferenced values, move-based
exchange fallback, and invocability constraints. The file uses the local assertions and helper
iterator archetypes in the source to check both specified behavior and the constraints that should
reject invalid uses.

## Important APIs and Data Structures
Primary APIs referenced: `std::ranges::iter_swap`, `std::is_invocable_v`. Local declarations and
helper data structures include `I`, `HasIterSwap`, `StructWithNotMoreSpecializedIterSwap`,
`NodiscardIterSwap`, `HasRangesSwap`, `HasRangesSwapWrapper`, `B`, `A`, `MoveOnly2`, `MoveOnly1`,
`Incomplete`, `T`, `Holder`, `iter_swap`, `ensureVoidCast`, `swap`, `test`, `IterSwapT`. The leading
standard synopsis comments identify: `template<class I>` `unspecified iter_swap;`.

## Control Flow
Most behavior is concentrated in a `test` helper that constructs representative iterators or
containers, performs the operation under test, and checks state with `assert` plus type properties
with `static_assert` or `ASSERT_SAME_TYPE`. `main` calls the helper at runtime and, where possible,
also as a `static_assert` to verify constant-evaluation behavior.

## Dependencies
Includes used directly by this file: `<iterator>`, `<array>`, `<cassert>`, `<type_traits>`,
`<utility>`, `"../unqualified_lookup_wrapper.h"`, `"test_iterators.h"`. The quoted headers are local
libc++ test support and provide iterator archetypes, constexpr containers, or assertion macros used
only through this test surface. The production dependency under test is the standard `<iterator>`
header.

## Integration Points
The file integrates with the libc++ standard conformance test suite as a targeted test for
std::ranges::iter_swap customization point. Its filename suffix selects the lit mode: `.pass.cpp`
for build-and-run, `.compile.pass.cpp` for compile-only success, `.verify.cpp` or
`.compile.fail.cpp` for expected diagnostics.

## Risks
The test assumes C++20 iterator/ranges facilities; running it in earlier modes would be invalid
noise rather than a library regression. Coverage depends on libc++ test iterator archetypes
accurately modeling the named iterator categories and concept boundaries. The file accounts for
different runtime versus constant-evaluation move counts; removing that distinction could create
false failures. Several checks rely on ADL-visible friend functions; namespace or signature changes
can silently move the test onto a fallback path.

## Test and Build Signals
Lit directives: `UNSUPPORTED: c++03, c++11, c++14, c++17`. Assertion signals in the source: `16`
runtime `assert` calls, `23` `static_assert` checks, `0` `ASSERT_SAME_TYPE` checks, `0` expected-
error annotations, and `0` expected-warning annotations. A normal libc++ lit run should compile,
link, execute, and return zero; many C++20 files also require the constexpr `static_assert(test())`
path to compile.
