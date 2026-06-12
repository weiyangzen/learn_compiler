# Research: sources/gcc/libstdc++-v3/include/bits/move.h

## Purpose
`bits/move.h` is libstdc++'s core value-category utility header. It provides the internal and standard building blocks for address acquisition, perfect forwarding, moves, conditional moves, exchange, and generic `swap`.

## Important APIs/Data Structures
- Internal `std::__addressof` and public `std::addressof`.
- `std::forward`, `std::move`, and `std::move_if_noexcept`.
- `__like_impl`, `__like_t`, and `forward_like` for C++23 qualifier-preserving forwarding.
- Internal `std::__exchange`.
- Generic `swap(T&, T&)` and array `swap(T(&)[N], T(&)[N])`.
- Compatibility macros `_GLIBCXX_FWDREF`, `_GLIBCXX_MOVE`, and `_GLIBCXX_FORWARD`.

## Control Flow
- `forward` and `move` are pure casts, but their overload sets and `static_assert` enforce correct value-category usage.
- `move_if_noexcept` selects between `const T&` and `T&&` using trait composition in `__move_if_noexcept_cond`.
- `addressof` uses `__builtin_addressof` to bypass overloaded `operator&`.
- `__exchange` moves out the old value, assigns the new one with forwarding, and returns the saved old state.
- `swap` moves through a temporary; the array overload iterates element-by-element and recursively calls `swap`.

## Dependencies
- `bits/c++config.h` for configuration.
- `type_traits` in C++11+ modes, and `bits/concept_check.h` in pre-C++11 mode.
- Compiler builtins such as `__builtin_addressof`.

## Integration Points
- This header is foundational for allocators, containers, tuple-like utilities, optional/variant-like types, and generic algorithm code.
- `swap` constraints deliberately exclude tuple-like types so their dedicated overload sets can participate.
- The forwarding macros are used throughout older libstdc++ internals that need portable pre/post-C++11 spelling.

## Risks
- Small changes here have broad blast radius because nearly every template-heavy component depends on these utilities.
- Qualifier propagation in `forward_like` and the tuple-like exclusion in `swap` are subtle and easy to regress.
- Pre-C++11 compatibility paths still exist, increasing maintenance complexity and test matrix size.

## Test/Build Signals
- Key signals are forwarding-category tests, `move_if_noexcept` selection behavior, `addressof` with overloaded `operator&`, and ADL-safe `swap` behavior.
- Array swap and constrained `swap` coverage matter because they are common generic-library choke points.
- Most failures appear as template substitution, overload resolution, or noexcept/trait mismatches during container and utility builds.
