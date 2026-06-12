# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/string-integer-assignment.cpp

## Purpose
This fixture tests `bugprone-string-integer-assignment`, which warns when assigning or appending integers to strings where the integer would be interpreted as a character code rather than decimal text.

## Important APIs/Data Structures
The file includes `<string>`, declares `std::tolower`, `std::toupper`, global `tolower`/`toupper`, `MyArcaneChar`, and `kCharConstant`. It uses `std::string`, `std::wstring`, and `std::basic_string<MyArcaneChar>`.

## Control Flow
`main` covers assignment, `+=`, literal integers, variables, char casts, wide strings, character-producing expressions, bitwise and modulo expressions, ternaries, and string element operations. A template instantiation checks dependent constant handling.

## Dependencies
The RUN line uses `%check_clang_tidy` with `-fno-delayed-template-parsing`. Fix checks expect replacements such as character literals, string literals, `std::to_string`, and `std::to_wstring`.

## Integration Points
The fixture validates expression classification, char-like exceptions, custom character type behavior, wide-string fix-it generation, template instantiation, and suppression for common character transforms.

## Risks
The checker must distinguish genuine character arithmetic from numeric-to-text intent. Over-eager warnings would break idioms like `toupper`, masking, indexed characters, or narrow custom character strings.

## Test/Build Signals
Passing means expected warnings and fix-its are produced for numeric text intent while accepted character-code idioms remain diagnostic-free.
