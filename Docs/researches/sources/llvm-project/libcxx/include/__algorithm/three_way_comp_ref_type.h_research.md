# Research: sources/llvm-project/libcxx/include/__algorithm/three_way_comp_ref_type.h

## Purpose
Provides a comparator reference wrapper for three-way comparison algorithms, mainly to preserve reference semantics and debug checking around comparison objects.

## Important APIs/Data Structures
Defines `__three_way_comp_ref_type` and related conditional aliasing around debug/hardening modes. Important data structures are comparator references and wrapper call operators returning comparison category results.

## Control Flow
Algorithms bind a comparator through this helper before passing it deeper into implementation code. The wrapper forwards calls to the original comparator and, in enabled modes, can participate in consistency checks similar to binary comparator wrappers.

## Dependencies
Depends on configuration, comparison category support, utility forwarding, and type traits required to store and call comparator references.

## Integration Points
Used by three-way comparison aware algorithms such as lexicographical compare three-way or ranges comparison helpers. It parallels `comp_ref_type` for boolean strict-weak comparators.

## Risks
Incorrect forwarding can copy stateful comparators or alter value categories. Debug checks must not reject valid comparison category results or introduce runtime overhead in release builds.

## Test/Build Signals
Build/tests should cover custom stateful three-way comparators, comparison category return types, debug configuration, constexpr calls, and no extra copies where observable.
