# Research: sources/llvm-project/clang-tools-extra/test/clang-move/Inputs/helper_decls_test.h

## Purpose
This is an input fixture for clang-move helper decls test tests. It defines the declarations, definitions, helper symbols, macros, or compile-command template that the main move tests copy into temporary source trees.

## Important APIs/Data Structures
- Namespaces covered: a, b
- Key declarations: class Class1, class Class2, class Class3, class Class4, class Class5, class Class6, class Class7
- Callable/tested functions or methods: f, g, Fun1, Fun2, Fun3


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

