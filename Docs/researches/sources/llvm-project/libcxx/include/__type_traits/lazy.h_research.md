# Research: sources/llvm-project/libcxx/include/__type_traits/lazy.h

## Purpose
Defines the internal `_Lazy` metafunction adapter, used to defer instantiation of a template until the lazy wrapper itself is selected.

## Important APIs/Data Structures
`_Lazy<Func, Args...>` simply inherits from `Func<Args...>`. The wrapper is intentionally minimal so it can participate in conditional traits without introducing new members.

## Control Flow
A template is named with arguments but only instantiated when `_Lazy` is instantiated by an enclosing metaprogramming branch.

## Dependencies
Only includes `__config` for namespace and ABI macros.

## Integration Points
Useful in trait combinators where immediate instantiation of an ill-formed branch would break SFINAE. It is internal to libc++ type-trait machinery.

## Risks
The wrapper does not protect against instantiation once selected; callers still need to ensure the chosen branch is valid. It also forwards all public base members, which is expected but should be kept simple.

## Test/Build Signals
Compile-only SFINAE tests should confirm that unselected lazy branches do not instantiate and selected branches preserve the wrapped trait result.
