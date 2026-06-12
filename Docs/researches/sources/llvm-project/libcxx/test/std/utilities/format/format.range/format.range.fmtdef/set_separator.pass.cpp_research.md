# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.range/format.range.fmtdef/set_separator.pass.cpp

## Purpose
This test validates `range-default-formatter<sequence>::set_separator`. It ensures the separator setter is `noexcept`, usable during constant evaluation, and visible in runtime output.

## Important APIs/Data Structures
The tested object is `std::formatter<std::vector<int>, CharT>`. The key API is `formatter.set_separator(sep)`, with output checked through manual `formatter.format`.

## Control Flow
`test_setter` assigns `sep` as the separator and statically checks the setter's `noexcept` property. At runtime it formats `std::vector<int>{0, 42, 99}` using a manually created format context and expects `[0sep42sep99]`. `main` runs both runtime and `static_assert` paths.

## Dependencies
The file includes `<format>`, `<vector>`, iterators, type traits, and helper headers for string adaptation and format-context creation.

## Integration Points
This file tests formatter customization state for sequence range formatting and verifies that custom separators are honored by the public `std::formatter` specialization.

## Risks
As with bracket setting, state is validated only by later output. Constant-evaluation coverage checks callability and signature rather than formatted text.

## Test/Build Signals
The file is C++23-only and disabled for a GCC always-inline issue. It passes when runtime assertions and `static_assert(test())` both succeed.
