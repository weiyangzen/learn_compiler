# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/deprecated-ios-base-aliases.cpp

## Purpose
This test validates `modernize-deprecated-ios-base-aliases`, which replaces deprecated `std::ios_base` nested type names such as `io_state`, `open_mode`, and `seek_dir` with modern aliases.

## Important APIs/Data Structures
- Local `std::ios_base` and `std::basic_ios` fixtures define deprecated aliases and stream position aliases.
- Test sites include function return types, parameters, fields, typedefs, using aliases, constructors, temporaries, pointers, cv-qualified declarations, inherited type names, templates, and macros.
- `CHECK-FIXES` verifies replacements like `iostate`, `openmode`, and `seekdir` while preserving qualifier spacing.

## Control Flow
The file moves from declarations to member fields, local variables, using namespace cases, macro cases, function definitions, false positives on unrelated classes, and templates. The check must identify aliases belonging to `std::ios_base` even when inherited through `std::basic_ios`, while avoiding unrelated `io_state` names.

## Dependencies
No real standard library headers are used; the needed `std` fixtures are declared locally. The test depends on `%check_clang_tidy` and the check's AST matching of nested type aliases.

## Integration Points
This integrates the check with nested-name specifiers, inherited aliases, typedef and using declarations, macro source locations, dependent template contexts, and fix-it eligibility. `streampos` and `streamoff` are warned but not necessarily fixed in the shown cases.

## Risks
Main risks include replacing unrelated aliases with the same name, failing in dependent or inherited contexts, altering whitespace around `std :: ios_base ::`, and attempting unsafe macro fixes. Template cases are especially sensitive to type resolution.

## Test/Build Signals
The RUN line is `%check_clang_tidy %s modernize-deprecated-ios-base-aliases %t`. Passing requires expected warnings and fix-its across ordinary, inherited, macro, and template contexts.
