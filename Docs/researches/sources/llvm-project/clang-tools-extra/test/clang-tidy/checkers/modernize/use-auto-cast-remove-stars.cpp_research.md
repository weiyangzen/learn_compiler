# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-auto-cast-remove-stars.cpp

## Purpose
This file tests `modernize-use-auto` for cast-based initializers when `RemoveStars` is enabled. It verifies that pointer and reference declarator stars are removed from the `auto` spelling where configured.

## Important APIs/Data Structures
The fixtures define classes `A`, `B`, and `C`; built-in casts; C-style casts; typedef-backed macro casts; template cast helpers such as `template_value_cast`, `template_pointer_cast`, and member template `S::template_member_get`; and a `StringRef` range case. The important option is `modernize-use-auto.RemoveStars: true` with `MinTypeNameLength: 0`.

## Control Flow
The checker runs with RTTI enabled. It walks static, dynamic, reinterpret, const, C-style, functional, macro-assisted, and template-cast initialization examples, expecting `auto` replacements without `*` in pointer declarations and with adjusted spacing for references.

## Dependencies
The file is self-contained except for compiler RTTI support via `-frtti`. It depends on clang-tidy's type matching and source range handling for declarators.

## Integration Points
It integrates cast-expression matching, template argument recognition, macro boundary behavior, multiple declarators, pointer/reference declarator rewriting, and the `RemoveStars` option. It also verifies that existing `auto` declarations and implicit template argument cases are ignored.

## Risks
Removing stars can produce confusing or invalid declarator spelling in multiple declarations, references, arrays, or macro-origin casts. The test documents known spacing quirks where the replacement may contain double spaces.

## Test/Build Signals
The `RUN` line uses `%check_clang_tidy` with `modernize-use-auto.RemoveStars: 'true'`, `MinTypeNameLength: '0'`, and `-frtti`. `CHECK-FIXES` expects forms like `auto b1 = static_cast<B *>(a)` rather than `auto *b1`.
