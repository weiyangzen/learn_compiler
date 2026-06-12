# Research: sources/llvm-project/libcxx/src/include/ryu/f2s.h

## Purpose

`f2s.h` declares the Ryu float-to-string entry point used by libc++ floating-point `std::to_chars`. It is the float counterpart to `d2s.h`, keeping the public internal declaration small and separate from implementation details.

## Important APIs and Data Structures

- `__f2s_buffered_n(char* _First, char* _Last, float __f, chars_format _Fmt)` writes a finite `float` into a caller-provided buffer and returns `to_chars_result`.
- The header does not define float constants; those are either embedded in implementation code or represented by generic traits in `to_chars_floating_point.h`.

## Control Flow

This header only declares the conversion function inside namespace `std`. Runtime control flow occurs in the implementation behind `__f2s_buffered_n()` and in the caller-side dispatcher in `ryu.h`.

## Dependencies

The file includes `<__config>` and relies on including contexts to provide declarations for `to_chars_result` and `chars_format`, normally through `ryu.h`.

## Integration Points

`ryu.h` includes this header and routes `_Floating_to_chars_ryu<float>()` to `__f2s_buffered_n()`. `to_chars_floating_point.h` calls that dispatcher for plain and non-hex format-only float conversions after handling signs and special values.

## Risks

The declaration must match the implementation exactly; ABI or noexcept mismatches can break libc++ builds. Because callers pass raw buffer bounds, the implementation must consistently return `errc::value_too_large` without overrunning.

## Test and Build Signals

Useful signals include successful float charconv builds, shortest float round-trip tests, format-only `general`, `fixed`, and `scientific` tests, buffer-boundary tests, and edge coverage for zero, subnormal floats, and maximum finite floats.
