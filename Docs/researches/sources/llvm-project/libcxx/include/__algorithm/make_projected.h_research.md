# Research: sources/llvm-project/libcxx/include/__algorithm/make_projected.h

## Purpose

`make_projected.h` creates comparator/projection adapters used by ranges algorithms.

## Important APIs/Data Structures

`__make_projected` and `__projected` combine a comparator with one or two projections while preserving reference semantics through `__perfect_forward` helpers. Visible declarations/signals in this header include `_Pred`, `_Proj`, `_ProjectedPred`, `_Tp`, `_T1`, `_T2`, `_Comp`, `_Proj1`, `_Proj2`, `__pred`, `__proj`, `__invoke`, `__make_projected`, `__make_projected_comp`.

## Control Flow

The adapter stores callable wrappers and invokes projections before comparator calls, avoiding extra layers when projections are identity-like.

## Dependencies

Direct dependencies are support headers `__config`, `__functional/identity.h`, `__functional/invoke.h`, `__type_traits/decay.h`, `__type_traits/enable_if.h`, `__type_traits/invoke.h`, `__type_traits/is_member_pointer.h`, `__utility/declval.h`, `__utility/forward.h`.

## Integration Points

Ranges algorithms use it to pass projection-aware comparisons into classic algorithm kernels.

## Risks

Callable lifetime, reference forwarding, and avoiding unnecessary wrapping are the subtle parts; incorrect forwarding can change move/copy behavior.

## Test/Build Signals

Tests should cover identity and non-identity projections, stateful comparators, move-only callable wrappers where supported, and binary/unary comparator forms.
