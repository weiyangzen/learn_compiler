# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/bugprone/switch-missing-default-case.cpp

## Purpose
This fixture tests `bugprone-switch-missing-default-case`, warning when a non-enum `switch` statement has no `default` label.

## Important APIs/Data Structures
The file defines `typedef int MyInt`, `enum EnumType { eE2 }`, and `typedef EnumType MyEnum`.

## Control Flow
`positive` switches on `int`, `MyInt`, and `getValue()` without defaults and expects warnings. `negative` shows exhaustive enum switches and integer switches with defaults. `testTemplate` is instantiated with both integer and enum values.

## Dependencies
The RUN line invokes `%check_clang_tidy %s bugprone-switch-missing-default-case %t`.

## Integration Points
It validates switch-statement matching, default-label discovery, typedef handling for enum vs non-enum conditions, and template instantiation behavior with `-fno-delayed-template-parsing`.

## Risks
The checker must balance exhaustive enum switches against defensive default requirements. Over-warning can conflict with compiler exhaustiveness diagnostics.

## Test/Build Signals
Passing means switch statements missing required defaults are diagnosed and default-present or accepted switches remain silent.
