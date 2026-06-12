# Research: sources/llvm-project/libcxx/include/__bit/byteswap.h

## Purpose

Implements C++23 `std::byteswap`, reversing byte order for integral values.

## Important APIs and Data Structures

Defines `byteswap(integral _Tp)` with overload behavior selected by `sizeof(_Tp)`. It uses builtin bswap operations for 16-, 32-, 64-, and optionally 128-bit integers.

## Control Flow

The function branches at compile time on type size. For 128-bit values it uses `__builtin_bswap128` when available, otherwise composes two 64-bit swaps. Unsupported integral sizes trigger a static assertion.

## Dependencies

Depends on arithmetic concepts, config, and `<cstdint>`. Most dependencies are libc++ configuration, C++ standard-version gates, integer concepts or traits, and compiler builtins. These headers integrate through `<bit>` and through other libc++ internals that need small constexpr bit primitives.

## Integration Points

Exposed through `<bit>` for endian conversions and serialization code.

## Risks

Signed integral handling relies on casts through builtins without changing object size. 128-bit fallback ordering and unsupported exotic integer widths are the main portability hazards.

## Test/Build Signals

Tests should cover signed and unsigned integral types of supported widths, constexpr operation, 128-bit configurations, and static rejection of unsupported sizes.
