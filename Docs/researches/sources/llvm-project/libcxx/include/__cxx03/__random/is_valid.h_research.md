# Research: sources/llvm-project/libcxx/include/__cxx03/__random/is_valid.h

## Purpose
Centralizes libc++ compile-time validation for random distribution result types and uniform random number generator types.

## Important APIs/Data Structures
Defines `__libcpp_random_is_valid_realtype`, `__libcpp_random_is_valid_inttype`, and `__libcpp_random_is_valid_urng`. Real types are limited to `float`, `double`, and `long double`. Integer types include standard signed/unsigned integer widths plus libc++ extensions for 8-bit and 128-bit integers when available. The URNG trait checks unsigned `result_type`, callable `operator()`, and compatible `min`/`max` return types.

## Control Flow
The real and integer traits are explicit specializations over supported types. The URNG trait uses a primary false template and a SFINAE specialization that inspects `declval<_Gp&>()()`, `_Gp::min()`, and `_Gp::max()` and requires exact unsigned result-type compatibility.

## Dependencies
Includes `enable_if`, `integral_constant`, `is_same`, `is_unsigned`, `declval`, and `cstdint`. It is pure header-only compile-time machinery.

## Integration Points
Random distributions use these traits in `static_assert` statements for result types and URNG parameters. The checks form a common contract across the random subsystem.

## Risks
Adding or removing supported result types changes user-visible template validity. URNG validation is stricter than simple duck typing and may reject nonconforming engines early; weakening it could allow undefined arithmetic in distribution code.

## Test/Build Signals
Compile tests should instantiate every supported result type and verify representative unsupported types fail. URNG tests should cover valid engines, engines with signed result types, missing min/max, wrong min/max return types, and non-callable objects.
