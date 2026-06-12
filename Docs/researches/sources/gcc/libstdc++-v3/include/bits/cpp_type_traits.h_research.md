# Research: sources/gcc/libstdc++-v3/include/bits/cpp_type_traits.h

## Purpose
This header defines libstdc++’s older internal compile-time trait machinery as constant-expression-friendly structs and enums. It classifies scalar categories, byte-like types, and low-level memory-operation safety so other library internals can choose optimized paths without depending solely on modern standard traits.

## Important APIs/Data Structures
- Boolean marker types: `__true_type`, `__false_type`, and selector `__truth_type<bool>`.
- Composition/equality traits: `__traitor` and `__are_same`.
- Type-category traits: `__is_integer`, `__is_floating`, `__is_arithmetic`, `__is_byte`, and `__is_move_iterator`.
- Memory-safety traits: `__is_nonvolatile_trivially_copyable`, `__memcpyable`, `__memcpyable_integer`, `__memcmpable`, `__is_memcmp_ordered`, and `__is_memcmp_ordered_with`.
- Utility hooks: `__can_use_memchr_for_find` variable template and fallback `__miter_base`.
- The traits expose both `enum { __value = ... }` and a `__type` alias in several cases, which older libstdc++ code uses directly in overload selection and template metaprogramming.

## Control Flow
1. Fundamental category traits start from pessimistic primary templates with `__value = 0`.
2. Specializations mark supported integer, floating-point, byte-like, and implementation-defined extended numeric types as true.
3. Composite traits such as `__is_arithmetic` or `__traitor` combine simpler traits by OR-ing the underlying `__value` constants.
4. Memory-operation traits refine eligibility further: volatile types are excluded, equal-sized heterogeneous integer copies are selectively permitted, and endian-sensitive rules govern whether `memcmp` ordering is meaningful.
5. Variable-template helpers like `__can_use_memchr_for_find` then expose concise yes/no decisions for algorithm code paths.

## Dependencies
- Includes `bits/c++config.h` and `bits/version.h` for feature-test macros and platform configuration.
- Optionally includes `<type_traits>` when variable-template support is enabled so it can use `is_same_v` and `is_integral_v`.
- Relies on compiler builtins and predefined macros such as `__is_trivially_copyable`, `__BYTE_ORDER__`, `__ORDER_BIG_ENDIAN__`, `__CHAR_BIT__`, and floating-type feature macros.

## Integration Points
- Intended for internal consumers such as algorithm and container headers that need cheap compile-time dispatch for copying, comparison, and search optimizations.
- `__memcpyable`, `__memcmpable`, and `__can_use_memchr_for_find` directly support optimized implementations in low-level algorithms.
- `__miter_base` is explicitly documented as a fallback for logic also referenced from `bits/stl_iterator.h`.
- The header bridges older libstdc++ conventions with newer standard trait support instead of replacing them outright.

## Risks
- These traits encode platform assumptions about integer widths, endianness, floating formats, and extended builtin types; portability bugs can surface when those assumptions drift.
- The distinction between “well-formed to use `memcmp`/`memcpy`” and “semantically correct for a specific algorithm” is easy to misuse.
- Because many traits expose raw integral constants instead of concept-style constraints, incorrect use can silently select the wrong optimization path.
- Feature-macro gating means behavior can vary materially across language modes and targets.

## Test/Build Signals
- This header is lightweight but foundational: build breaks here would fan out into many libstdc++ algorithms and containers.
- The comments explicitly call out uses in optimized `memcmp`/`memchr`/`memcpy`-style paths, so tests for `std::copy`, `std::equal`, lexicographical comparisons, and character search routines are the main functional signals.
- Platform-matrix testing matters because many specializations are conditional on target macros and available extended types.
