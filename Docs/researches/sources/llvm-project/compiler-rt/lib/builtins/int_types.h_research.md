# Research: sources/llvm-project/compiler-rt/lib/builtins/int_types.h

## Purpose
Internal type and representation header for compiler-rt integer and floating builtins.

## Important APIs/Data Structures
Defines aliases `si_int`/`su_int`, `di_int`/`du_int`, optional `ti_int`/`tu_int`, CLZ/CTZ macros, high/low word unions (`dwords`, `udwords`, optional `twords`/`utwords`), floating representation unions/structs, `xf_float`, `tf_float`, and target capability macros such as `CRT_HAS_128BIT`, `CRT_HAS_FLOATING_POINT`, `HAS_80_BIT_LONG_DOUBLE`, `CRT_HAS_F128`, and `CRT_HAS_IEEE_TF`.

## Control Flow
Preprocessor control flow detects 128-bit integer availability, freestanding floating restrictions, 80-bit long double targets, PowerPC and generic quad representations, and compiler support for `__float128`. Endianness macros select union field order.

## Dependencies
Includes `int_endianness.h` and depends on standard integer/limit macros made available by `int_lib.h` include ordering.

## Integration Points
Used across nearly all builtins for stable ABI-sized types and for splitting/reassembling multiword values.

## Risks
Target-detection mistakes can disable needed builtins or select the wrong long-double/quad ABI. Union layout relies on correct endian detection and compiler support for mode attributes.

## Test/Build Signals
Build signal is successful compilation across 32/64-bit, big/little-endian, MSVC, SPIR-V, PowerPC, x86 long-double, and no-floating freestanding targets. Tests should validate sizes, word order, and quad/long-double feature macros.
