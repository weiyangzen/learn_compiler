# Research: sources/llvm-project/libc/test/src/stdlib/StrtolTest.h

## Purpose
`sources/llvm-project/libc/test/src/stdlib/StrtolTest.h` is the shared integer string-conversion harness for signed and unsigned `strto*` routines. It centralizes base validation, whitespace/sign handling, range boundaries, end-pointer behavior, and automatic base selection.

## Important APIs/Data Structures
The central type is `template <typename ReturnT> struct StrtoTest`, derived from `ErrnoCheckingTest`. Important members are `FunctionT`, `T_MAX`, `T_MIN`, and methods such as `InvalidBase`, `CleanBaseTenDecode`, `MessyBaseTenDecode`, `DecodeInOtherBases`, `CleanBaseSixteenDecode`, `MessyBaseSixteenDecode`, and `AutomaticBaseSelection`. `STRTOL_TEST(name, func)` emits the concrete fixtures.

## Control Flow
The generated tests call the supplied function repeatedly and assert the converted value, `errno`, and `str_end` offset. The base sweep constructs one-, two-, and three-character strings using `internal::int_to_b36_char`, with a GPU-specific loop limit to avoid excessive runtime.

## Dependencies
Dependencies include `CPP/limits`, `CPP/type_traits`, `ctype_utils`, architecture property macros, `ErrnoCheckingTest`, and `Test.h`. The concrete wrappers provide the libc function or internal conversion adapter.

## Integration Points
It integrates with `strtol`, `strtoll`, `strtoul`, `strtoull`, and internal 32/64-bit conversion tests. It is the primary reusable oracle for LLVM libc integer parsing semantics.

## Risks
Risks include conditional behavior by return signedness and width, especially for negative overflow and unsigned conversions. Locale-specific parsing, errno preservation on success, and very long nonnumeric prefixes are not exhaustively covered beyond the selected cases.

## Test/Build Signals
Build signal: macro-generated tests compile and derive the expected return type from the function. Test signal: values, end offsets, invalid base `EINVAL`, overflow `ERANGE`, hexadecimal prefixes, octal prefixes, and base-36 digit limits all match expectations.
