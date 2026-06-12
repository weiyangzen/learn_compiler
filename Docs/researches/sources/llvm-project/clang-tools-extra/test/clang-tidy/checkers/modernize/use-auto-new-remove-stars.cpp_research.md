# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-auto-new-remove-stars.cpp

## Purpose
This file tests `modernize-use-auto` for `new` initializers with `RemoveStars` enabled. It verifies that pointer declarators initialized directly by `new` can be rewritten to plain `auto` forms.

## Important APIs/Data Structures
The fixtures define `MyType`, `MyDerivedType`, local `SType`, typedef `int_p`, array-new expressions, pointer-to-pointer declarations, `static`, `const`, and `volatile` qualifiers, and multiple declarator lists. The key options are `RemoveStars: true` and `MinTypeNameLength: 0`.

## Control Flow
The checker scans single declarations, qualified declarations, arrays, direct-initialization with parentheses, multiple declarators, typedef-backed pointer declarations, and existing `auto` declarations. Positive cases expect fixes such as `auto a_new = new MyType()`; negative cases include derived allocation assigned to base pointer, `void *`, complex function-pointer allocation, and partial declarator lists.

## Dependencies
The file is self-contained and depends only on clang-tidy's use-auto checker. It includes a FIXME documenting known double-space formatting after removing stars.

## Integration Points
It integrates `new` expression matching with declarator rewriting, typedef desugaring, multiple declarator handling, qualifiers, and the `RemoveStars` configuration.

## Risks
Removing stars in multiple declarations or typedef-backed declarations can change readability or produce malformed spacing. Rewriting base-pointer initializations from derived `new` expressions can change the deduced type, so those cases must stay negative.

## Test/Build Signals
The `RUN` line configures `modernize-use-auto.RemoveStars: 'true'` and `MinTypeNameLength: '0'`. Passing requires expected diagnostics and fixes with starless `auto` declarations.
