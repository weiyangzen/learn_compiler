# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-override-templates.cpp

## Purpose
This test validates `modernize-use-override.IgnoreTemplateInstantiations`.

## Important APIs/Data Structures
Template `Derived<T>` inherits from template parameter bases, and `Derived2<T>` inherits from both dependent `BaseS<T>` and concrete `BaseU`.

## Control Flow
The check runs with template-instantiation diagnostics ignored. Overrides discovered only through template instantiation should not warn, but the non-template base override `boo3` should.

## Dependencies
It depends on template instantiation tracking, dependent base analysis, and ordinary override matching.

## Integration Points
The file integrates check filtering with Clang's source of override information: dependent instantiation versus non-dependent base class.

## Risks
Warnings from template instantiations can be noisy and duplicated. Conversely, suppressing all template-contained methods would miss real overrides from concrete bases.

## Test/Build Signals
Passing requires no warnings for `foo`, `foo2`, `boo`, or `boo2`, and one fix for `boo3() override`.
