# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.formatter.spec/formatter.pointer.pass.cpp

## Purpose
This test validates pointer formatter specializations for `nullptr_t`, `void*`, and `const void*`.

## Important APIs/Data Structures
The tested type is `std::formatter<PointerT, CharT>`. Expected non-null pointer output is lowercase hexadecimal with a `0x` prefix, computed from `reinterpret_cast<std::uintptr_t>(arg)`.

## Control Flow
Helpers parse specs, verify returned iterators, format pointer values, and compare output. The matrix checks null pointers, small address-like constants, `0xffff`, and `PointerT(-1)` with computed expected output.

## Dependencies
The file includes `<format>`, `<array>`, `<cassert>`, `<charconv>`, `<cmath>`, `<concepts>`, `<cstdint>`, `<iterator>`, `<memory>`, `<string>`, `<type_traits>`, and helper headers. It skips a known GCC always-inline issue.

## Integration Points
Pointer formatting is part of the core formatter specialization set and is used for `std::format("{}", static_cast<void*>(...))`.

## Risks
Pointer value formatting is implementation-sensitive for invalid-but-cast integer values. Prefix, casing, and null representation must remain consistent. Converting through `uintptr_t` assumes the implementation supports that representation.

## Test/Build Signals
Success is runtime assertion success for `char` and optional `wchar_t`. Null pointers must format as `0x0`.
