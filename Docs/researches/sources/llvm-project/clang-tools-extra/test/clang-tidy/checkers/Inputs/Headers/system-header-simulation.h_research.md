# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/Inputs/Headers/system-header-simulation.h

## Purpose
This file is a clang-tidy test fixture header/source for system header simulation. It provides lightweight declarations that checker tests can include instead of depending on the host system or real third-party libraries.

## Important APIs/Data Structures
- Namespaces covered: std, detail
- Key declarations: class T, struct integral_constant, typedef T value_type;, typedef integral_constant type;, using bool_constant = integral_constant<bool, B>;, using true_type = bool_constant<true>;, using false_type = bool_constant<false>;, struct is_error_code_enum, enum io_errc, class tuple, ... plus 9 more
- Callable/tested functions or methods: swap, operator, swap<short>, less<void>::operator


## Control Flow
- The file is parsed only when included by a checker test; control flow is limited to declarations or tiny definitions needed to form the target AST.


## Dependencies
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.


## Integration Points
- Integrated as an included or copied fixture for nearby clang-tidy lit tests; it is not normally run by itself.


## Risks
- This mock system/STL header must stay minimal but semantically close enough for checker AST matching.


## Test/Build Signals
- No standalone RUN line; signal comes from consuming tests that include or copy this fixture.
- File size signal: 80 source line(s), useful for spotting accidental truncation in future edits.

