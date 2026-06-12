# Research: sources/llvm-project/libcxx/include/__type_traits/unwrap_ref.h

## Purpose
Implements reference-wrapper unwrapping traits used by invocation and tuple-like construction.

## Important APIs/Data Structures
`__unwrap_reference<T>` maps `reference_wrapper<U>` to `U&`; `__unwrap_ref_decay_t<T>` decays then unwraps. C++20 public `unwrap_reference`, `unwrap_reference_t`, `unwrap_ref_decay`, and `unwrap_ref_decay_t` expose the standard API.

## Control Flow
A primary template returns `T`; one specialization handles `reference_wrapper<T>`. The decay variant applies `__decay_t` before the specialization lookup.

## Dependencies
Includes a forward declaration of `reference_wrapper` and `decay.h`.

## Integration Points
Used by `make_tuple`, callable adaptation, and public `<type_traits>` for reference-wrapper aware transformations.

## Risks
Requires only the forward-declared wrapper shape; changing `reference_wrapper` namespace/type identity would break specialization. Decay can intentionally strip cvref before unwrapping.

## Test/Build Signals
Static assertions should cover raw types, `reference_wrapper<T>`, cvref wrappers, decay behavior, and C++20 public names.
