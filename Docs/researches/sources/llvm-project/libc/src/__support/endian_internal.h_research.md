# Research: sources/llvm-project/libc/src/__support/endian_internal.h

## Purpose
Defines compile-time endianness conversion helpers for unsigned integer widths used by libc internals.

## Important APIs/Data Structures
- `internal::Endian<ORDER>` exposes `IS_LITTLE`, `IS_BIG`, `to_big_endian<T>`, and `to_little_endian<T>`.
- Explicit specializations cover `uint8_t`, `uint16_t`, `uint32_t`, and `uint64_t` for little-endian and big-endian orders.
- `using Endian = internal::Endian<__BYTE_ORDER__>;` binds helpers to the target byte order.

## Control Flow
- Non-MSVC builds require compiler-provided `__BYTE_ORDER__`, `__ORDER_LITTLE_ENDIAN__`, and `__ORDER_BIG_ENDIAN__`.
- MSVC is normalized to big-endian macro values in this file because the compiler lacks the same predefined macros.
- Conversions either return the value unchanged or call `cpp::byteswap` depending on source and target order.

## Dependencies
- Depends on libc integer proxies, `cpp::byteswap`, `common.h`, and `config.h`.
- Avoids generic fallbacks to prevent accidental integer promotions and unsupported middle-endian behavior.

## Integration Points
- Used by serialization, hashing, and binary format helpers that require explicit byte order.
- Compile-time type specialization makes unsupported widths fail during compilation.

## Risks
- The MSVC macro shim needs careful validation because it does not mirror actual Windows little-endian hardware in the same way as GCC/Clang macros.
- Middle-endian or nonstandard targets intentionally have no fallback.

## Test/Build Signals
- Cross-compilation builds for big-endian and little-endian targets should verify swapped and unchanged outputs.
- Compile tests should reject unsupported integer sizes rather than selecting an unsafe generic path.
