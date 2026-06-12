# Research: sources/llvm-project/libc/src/__support/big_int.h

## Purpose
This header implements fixed-width signed and unsigned multiword integers for libc numeric code that needs widths beyond native integer types or constexpr arbitrary-width arithmetic.

## Important APIs/Data Structures
Important APIs/data structures include `template <typename T> LIBC_INLINE constexpr auto split(T value)`, `template <typename T> LIBC_INLINE constexpr T lo(const DoubleWide<T> &value)`, `template <typename T> LIBC_INLINE constexpr T hi(const DoubleWide<T> &value)`, `template <typename T> LIBC_INLINE constexpr half_width_t<T> lo(T value)`, `template <typename T> LIBC_INLINE constexpr half_width_t<T> hi(T value)`, `template <typename word> LIBC_INLINE constexpr DoubleWide<word> mul2(word a, word b)`, `template <typename Function, typename word, size_t N, size_t M> LIBC_INLINE constexpr word inplace_binop(Function op_with_carry, cpp::array<word, N> &dst, const cpp::array<word, M> &rhs)`, `template <typename word, size_t N, size_t M> LIBC_INLINE constexpr word add_with_carry(cpp::array<word, N> &dst, const cpp::array<word, M> &rhs)`, `template <typename word, size_t N, size_t M> LIBC_INLINE constexpr word sub_with_borrow(cpp::array<word, N> &dst, const cpp::array<word, M> &rhs)`, `template <typename word, size_t N> LIBC_INLINE constexpr word mul_add_with_carry(cpp::array<word, N> &dst, word b, word c)`.

## Control Flow
Control flow is constexpr arithmetic over word arrays: operations propagate carry/borrow, perform multiword multiplication/division, extend signs, shift words/bits, and compare fixed-width values.

## Dependencies
Dependencies are visible through includes: proxy/public ABI headers "hdr/stdint_proxy.h"; libc support headers "src/__support/CPP/array.h", "src/__support/CPP/bit.h" // countl_zero, "src/__support/CPP/limits.h", "src/__support/CPP/optional.h", "src/__support/CPP/type_traits.h" ...; system/compiler headers <stddef.h> // For size_t.

## Integration Points
Integration point is the `sources/llvm-project/libc/src/__support` support layer. Consumers include this file or depend on its CMake target to share the utility without duplicating platform or table logic.

## Risks
Risks: API contracts here are low-level and usually close to ABI, allocation, or constexpr table assumptions; type/layout changes can break downstream support code even when this file still compiles. Preprocessor branches also need coverage for the intended platform matrix.

## Test/Build Signals
Build signal is template instantiation across integer widths. Arithmetic tests should cover signed/unsigned construction, carry/borrow, multiplication, division, shifting, comparisons, and bit casts.
