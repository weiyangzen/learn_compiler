# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-string-view.cpp

## Purpose
This is the main regression test for converting safe `std::string`/`std::wstring` return values to string-view return types with `modernize-use-string-view`.

## Important APIs/Data Structures
It uses `<string>`, `<utility>`, `std::string_view`, `std::wstring_view`, `std::basic_string`, type aliases, templates, classes with member functions, virtual methods, macros, and conditional compilation.

## Control Flow
Positive cases return literals, literal concatenations, raw literals, empty strings, initializer lists, switch/if/ternary literal flows, class methods, declarations plus out-of-line definitions, macros, and simple aliases. Negative cases include name-based ignored functions, local string variables, dynamic concatenation, mixed safe/unsafe returns, explicit temporary string construction, local buffers, virtual overrides, templates, references, auto returns, conversions, lambdas, and preprocessor-dependent return types.

## Dependencies
The test runs in C++17-or-later mode through `%check_clang_tidy`. It relies on the checker's default ignored function names and on standard string/view declarations provided by the test environment.

## Integration Points
The file exercises return-value safety analysis, type alias resolution, fix-it placement for definitions and declarations, macro limitations, and conservative exclusions that avoid dangling `string_view` results.

## Risks
The primary risk is creating dangling views when the returned string is derived from a local, parameter, buffer, temporary, or dynamically computed value. Another risk is over-skipping safe literals because of surrounding control flow or template specialization.

## Test/Build Signals
Expected warnings and fix-its mark safe conversions. Absence of checks in negative sections is also significant: extra diagnostics there indicate unsafe or overly aggressive analysis.
