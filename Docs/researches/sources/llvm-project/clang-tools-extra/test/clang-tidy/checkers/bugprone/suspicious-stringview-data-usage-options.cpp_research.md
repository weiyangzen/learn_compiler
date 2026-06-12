# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/suspicious-stringview-data-usage-options.cpp

## Purpose
This fixture tests configurable behavior of `bugprone-suspicious-stringview-data-usage`, especially custom string-view types and allowed callees.

## Important APIs/Data Structures
It includes `<string>`, defines `custom::StrView` with `data()` and `size()`, declares `unsafe_func`, `safe_func`, `SafeClass`, and `UnsafeClass`.

## Control Flow
Test functions call unsafe and allowed functions with `sv.data()`. They also verify that configured custom string-view types are matched and unconfigured `std::string_view` is not matched under the custom type setting.

## Dependencies
The RUN line configures `StringViewTypes: ::custom::StrView` and `AllowedCallees: ::safe_func;SafeClass`.

## Integration Points
It validates option parsing, qualified type matching, callee allow-list matching for functions and classes, and separation between configured and default string-view types.

## Risks
Mis-parsed allow lists can suppress real warnings or warn inside approved APIs. Type matching must be fully qualified enough to avoid unrelated `StrView` types.

## Test/Build Signals
Passing means warnings appear only for configured unsafe calls and are suppressed for allowed callees and non-matched string-view types.
