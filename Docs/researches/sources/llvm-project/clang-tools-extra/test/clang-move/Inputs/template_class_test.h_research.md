# Research: sources/llvm-project/clang-tools-extra/test/clang-move/Inputs/template_class_test.h

## Purpose
This is an input fixture for clang-move template class test tests. It defines the declarations, definitions, helper symbols, macros, or compile-command template that the main move tests copy into temporary source trees.

## Important APIs/Data Structures
- Key declarations: class A, class B
- Callable/tested functions or methods: f, g, h, k, A<T>::f, A<T>::h
- Preprocessor fixtures: #define TEMPLATE_CLASS_TEST_H


## Control Flow
- The fixture becomes input to clang-move tests after being copied into a temporary include/src tree; the main test controls which names are moved.


## Dependencies
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.


## Integration Points
- Integrated as an included or copied fixture for nearby clang-move lit tests; it is not normally run by itself.


## Risks
- Macro expansion locations are an intentional edge case; edits can change source ranges observed by tooling.
- Move tests are sensitive to include guards, namespace closing comments, helper declarations, and compile database path substitution.


## Test/Build Signals
- No standalone RUN line; signal comes from consuming tests that include or copy this fixture.
- File size signal: 30 source line(s), useful for spotting accidental truncation in future edits.

