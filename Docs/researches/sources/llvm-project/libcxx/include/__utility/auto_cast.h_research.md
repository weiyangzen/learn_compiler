# Research: sources/llvm-project/libcxx/include/__utility/auto_cast.h

## Purpose
Defines `_LIBCPP_AUTO_CAST`, an internal macro for casting an expression to its decayed type.

## Important APIs/Data Structures
`_LIBCPP_AUTO_CAST(expr)` expands to `static_cast<std::__decay_t<decltype((expr))>>(expr)`.

## Control Flow
The macro computes the expression type in unevaluated context, decays it, then performs an explicit static cast at the use site.

## Dependencies
Includes `decay.h` and `__config`.

## Integration Points
Used in library internals where return-type decay should mimic `auto` materialization while keeping explicit casts in macros.

## Risks
Macro form can double-expose syntax hazards and should only receive side-effect-safe expressions as intended by call sites. Static casts may reject conversions that implicit `auto` initialization would not.

## Test/Build Signals
Build tests should cover lvalue, array/function decay, cv stripping, and macro hygiene around include order.
