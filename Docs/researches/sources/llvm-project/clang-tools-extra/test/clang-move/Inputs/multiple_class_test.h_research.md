# Research: sources/llvm-project/clang-tools-extra/test/clang-move/Inputs/multiple_class_test.h

## Purpose
This is an input fixture for clang-move multiple class test tests. It defines the declarations, definitions, helper symbols, macros, or compile-command template that the main move tests copy into temporary source trees.

## Important APIs/Data Structures
- Namespaces covered: a, b, c
- Key declarations: class Move1, class Move2, class Move3, class Move4, class EnclosingMove5, class Nested, class NoMove
- Callable/tested functions or methods: f


## Control Flow
- The fixture becomes input to clang-move tests after being copied into a temporary include/src tree; the main test controls which names are moved.


## Dependencies
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.


## Integration Points
- Integrated as an included or copied fixture for nearby clang-move lit tests; it is not normally run by itself.


## Risks
- Move tests are sensitive to include guards, namespace closing comments, helper declarations, and compile database path substitution.


## Test/Build Signals
- No standalone RUN line; signal comes from consuming tests that include or copy this fixture.
- File size signal: 39 source line(s), useful for spotting accidental truncation in future edits.

