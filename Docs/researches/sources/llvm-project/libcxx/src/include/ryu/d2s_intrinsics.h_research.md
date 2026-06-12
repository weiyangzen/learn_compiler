# Research: sources/llvm-project/libcxx/src/include/ryu/d2s_intrinsics.h

## Purpose

`d2s_intrinsics.h` supplies the low-level integer arithmetic primitives required by Ryu's double conversion path. It abstracts 128-bit multiplication, right shifts, divisions by fixed decimal constants, and divisibility checks across MSVC, compilers with `__int128`, 64-bit targets, and 32-bit targets.

## Important APIs and Data Structures

- `__ryu_umul128()` computes a 128-bit product, returning the low word and storing the high word.
- `__ryu_shiftright128()` shifts a 128-bit value formed from high and low 64-bit words.
- `__umulh()` is provided on 32-bit targets to get the high half of a 64x64 product.
- `__div5()`, `__div10()`, `__div100()`, `__div1e8()`, `__div1e9()`, and `__mod1e9()` provide optimized divisions and modulus.
- `__pow5Factor()`, `__multipleOfPowerOf5()`, and `__multipleOfPowerOf2()` support trailing-zero and rounding decisions.

## Control Flow

Preprocessor branches first choose a 128-bit strategy: MSVC x64 intrinsics, compiler `unsigned __int128`, or a manual 32-bit limb multiplication fallback. Additional branches specialize constant division for 32-bit versus 64-bit targets. The divisibility helpers repeatedly divide by five or mask low bits to answer Ryu rounding predicates.

## Dependencies

The file includes `<__assert>`, `<__config>`, and `include/ryu/ryu.h`. It depends on platform macros such as `_M_X64`, `_MSC_VER`, `__SIZEOF_INT128__`, `__GNUC__`, `__clang__`, `__CUDACC__`, and `_LIBCPP_64_BIT`.

## Integration Points

Double Ryu code uses these helpers when multiplying binary significands by cached powers from `d2s_full_table.h` and when deciding whether decimal endpoints are exact multiples of powers of two or five. `ryu.h` defines and later undefines shared platform macros around this header family.

## Risks

The shift helpers assert that distances stay below 64; future algorithm changes requiring wider shifts would need new logic. The 32-bit constant-division paths are delicate performance workarounds and must preserve exact unsigned arithmetic. Macro selection must avoid using `__int128` in unsupported CUDA/MSVC configurations.

## Test and Build Signals

Build signals include successful charconv builds under MSVC x64, clang/GCC with `__int128`, and 32-bit configurations without native 128-bit support. Runtime signals include double conversion tests stressing rounding boundaries, divisibility by high powers of five, large decimal chunks, and sanitizer/UBSan-clean unsigned arithmetic.
