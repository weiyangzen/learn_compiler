# Research: sources/llvm-project/libcxx/test/std/utilities/function.objects/func.wrap/func.wrap.func/func.wrap.func.alg/swap.pass.cpp

## Purpose
Tests non-member `swap` for `std::function`, including empty/non-empty combinations, target preservation, and allocation behavior.

## Important APIs/Data Structures
Important entities are class `A` with construction/destruction counting and callable behavior, functions `g` and `h`, `std::function<int(int)>`, non-member `swap`, and allocation counter support from `count_new.h`.

## Control Flow
`main` creates functions holding different callables or empty states, swaps them in several combinations, and asserts truthiness, target results, object counts, and no unexpected allocation behavior.

## Dependencies
Direct includes are `<functional>`, `<cstdlib>`, `<cassert>`, `"test_macros.h"`, `"count_new.h"`, which keep the test focused on the named standard facility and the libc++ test support macros/helpers that appear in the source.

## Integration Points
This validates `std::function` small-object/type-erased storage management and the specified noexcept non-member swap algorithm.

## Risks
Swap bugs can leak/double-destroy targets, lose empty state, allocate unnecessarily, or leave wrappers pointing at the wrong erased manager.

## Test/Build Signals
Lit/build annotations: `UNSUPPORTED: c++03`. Runtime `assert` checks and compile-time `static_assert`/`ASSERT_SAME_TYPE` checks are the primary pass signals.
