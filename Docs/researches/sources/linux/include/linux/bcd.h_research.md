# Research: sources/linux/include/linux/bcd.h

## Purpose
This header defines helpers for converting between packed binary-coded decimal values and ordinary binary integers, a common need for RTCs, firmware tables, and legacy hardware registers.

## Important APIs/Data Structures
Macros `bcd2bin()`, `bin2bcd()`, and `bcd_is_valid()` are the primary interface. Constant-expression forms are `const_bcd2bin()`, `const_bin2bcd()`, and `const_bcd_is_valid()`. Runtime functions `_bcd2bin()` and `_bin2bcd()` are declared with `__attribute_const__`.

## Control Flow
For compile-time constant arguments, `bcd2bin()` and `bin2bcd()` expand to arithmetic macros. Non-constant arguments call the runtime functions. Validation checks that both nibbles are decimal digits.

## Dependencies
It depends on compiler helpers for `__builtin_constant_p` handling and on `u8` typing through included kernel compiler/type context.

## Integration Points
RTC drivers, platform firmware parsers, CMOS/NVRAM code, and device-register accessors can use these helpers to avoid repeated conversion logic.

## Risks
Risks include passing values outside a two-digit BCD range, assuming `bin2bcd()` validates input, and using `bcd_is_valid()` for ranges broader than packed byte BCD.

## Test/Build Signals
Useful tests cover constant and non-constant conversion paths, invalid nibbles such as `0x1a`, and edge values `0x00`, `0x09`, `0x10`, and `0x99`.
