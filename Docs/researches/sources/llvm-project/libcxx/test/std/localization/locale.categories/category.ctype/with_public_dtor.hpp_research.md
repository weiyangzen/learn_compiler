# Research: sources/llvm-project/libcxx/test/std/localization/locale.categories/category.ctype/with_public_dtor.hpp

## Purpose
- Provides a tiny test helper that exposes a public destructor for a facet-like type by deriving from it.

## Important APIs/Data Structures
- Template `with_public_dtor<T> : T` with a variadic forwarding constructor.
- `std::forward` from `<utility>` to preserve constructor argument value categories.

## Control Flow
- The header declares only the wrapper template. Constructing `with_public_dtor<T>` forwards all arguments to `T` and otherwise leaves behavior inherited.

## Dependencies
- Header dependencies visible in the file: `<utility>`.

## Integration Points
- Can be included by localization tests that need to instantiate or destroy a facet type whose destructor is protected in the standard interface.

## Risks
- The helper intentionally changes destructor accessibility through public inheritance; misuse outside tests could make protected-destruction assumptions invisible.

## Test/Build Signals
- No explicit lit `REQUIRES`, `UNSUPPORTED`, `XFAIL`, or additional compile flag annotations are present.
- The executable is assertion-driven: success is normal process exit after all `assert` and `static_assert` checks pass.

