# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.formatter/format.formatter.spec/formatter.handle.pass.cpp

## Purpose
This test validates user-defined formatter handling through `basic_format_arg<Context>::handle`.

## Important APIs/Data Structures
The file defines `enum class color` and specializes `std::formatter<color>` by deriving from `std::formatter<const char*>`. It formats enum values through a `color_names` lookup table.

## Control Flow
Helpers parse the format spec, verify parse return positions, create a format context containing a `color` argument, format it, and compare the result. `main()` checks `black`, `red`, and `gold`.

## Dependencies
It includes `<format>`, `<array>`, `<cassert>`, `<cmath>`, `<charconv>`, `<concepts>`, `<iterator>`, `<memory>`, `<string>`, `<type_traits>`, `test_format_context.h`, and `test_macros.h`.

## Integration Points
Program-defined formatter specializations are represented in format argument storage through handles. This test ensures a custom formatter can be invoked through the same parse/format pipeline as standard formatters.

## Risks
Handle dispatch can regress if type-erased formatter storage fails to preserve the concrete argument or context type. Deriving from another formatter also depends on parse and format delegation remaining valid.

## Test/Build Signals
Success is runtime assertion success with outputs `black`, `red`, and `gold`. The formatter must satisfy `std::semiregular`.
