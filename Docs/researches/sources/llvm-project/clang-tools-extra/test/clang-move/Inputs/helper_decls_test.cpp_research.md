# Research: sources/llvm-project/clang-tools-extra/test/clang-move/Inputs/helper_decls_test.cpp

## Purpose
This is an input fixture for clang-move helper decls test tests. It defines the declarations, definitions, helper symbols, macros, or compile-command template that the main move tests copy into temporary source trees.

## Important APIs/Data Structures
- Includes: #include "helper_decls_test.h"
- Namespaces covered: a, b
- Key declarations: class HelperC1, class HelperC2, class HelperC3, class HelperC4
- Callable/tested functions or methods: HelperFun1, HelperFun2, HelperFun3, HelperFun4, HelperFun6, Class1::f, Class2::f, Class3::f, Class4::f, Class5::f, ... plus 7 more


## Control Flow
- The fixture becomes input to clang-move tests after being copied into a temporary include/src tree; the main test controls which names are moved.


## Dependencies
- Source-level include dependencies are explicit in the include list above.
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.


## Integration Points
- Integrated as an included or copied fixture for nearby clang-move lit tests; it is not normally run by itself.


## Risks
- Move tests are sensitive to include guards, namespace closing comments, helper declarations, and compile database path substitution.


## Test/Build Signals
- No standalone RUN line; signal comes from consuming tests that include or copy this fixture.
- File size signal: 97 source line(s), useful for spotting accidental truncation in future edits.

