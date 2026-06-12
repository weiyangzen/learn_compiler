# Research: sources/gcc/libstdc++-v3/include/ext/typelist.h

## Purpose
This header implements a small compile-time typelist framework for GNU extensions. It models lists of types as nested cons cells and supplies common list transformations and visitors.

## Important APIs/data structures
- Core nodes: `typelist::null_type`, `typelist::node<Root>`, and `typelist::chain<Hd, Tl>`.
- Runtime visitors over compile-time type lists: `apply` and `apply_generator`.
- Metafunctions: `append`, `append_typelist`, `contains`, `filter`, `at_index`, `transform`, `flatten`, `from_first`, and `create1` through `create6`.
- Internal recursion helpers in `typelist::detail`, plus `_GLIBCXX_TYPELIST_CHAIN*` macros for constructing nested chains.

## Control flow
The interesting flow is template recursion. Visitor helpers instantiate recursive functors that walk `chain` nodes until `null_type`. List algorithms recursively transform or append chains and then rewrap the result in a `node<...>` so the public API always exposes a uniform root holder.

## Dependencies
The only direct dependency is `ext/type_traits.h`, mainly for `__conditional_type` in filter operations. Everything else is contained in this header.

## Integration points
This facility is intended for compile-time policy plumbing inside GNU extensions. Code can build type sequences, filter them with predicates, transform them with metafunctions, or visit them with generator functors that instantiate operations per type.

## Risks
This is older template metaprogramming infrastructure, so readability and diagnostics are the main costs. Recursion depth and macro-generated chain helpers also make it less ergonomic than modern variadic templates. The `create*` helpers stop at six elements publicly even though internal macros support larger raw chains.

## Test/build signals
Static-assert style tests over `contains`, `at_index`, `transform`, and `flatten` are the right build signals. Runtime smoke tests for `apply` and `apply_generator` can confirm that generated functors are invoked in order and with the expected type/value pairings.
