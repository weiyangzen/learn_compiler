# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/Inputs/Headers/std/string.h

## Purpose
This file is a clang-tidy test fixture header/source for string. It provides lightweight declarations that checker tests can include instead of depending on the host system or real third-party libraries.

## Important APIs/Data Structures
- Includes: #include "stddef.h"
- Callable/tested functions or methods: memcpy, strlen
- Preprocessor fixtures: #define _STRING_H_


## Control Flow
- The file is parsed only when included by a checker test; control flow is limited to declarations or tiny definitions needed to form the target AST.


## Dependencies
- Source-level include dependencies are explicit in the include list above.
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.


## Integration Points
- Integrated as an included or copied fixture for nearby clang-tidy lit tests; it is not normally run by itself.


## Risks
- This mock system/STL header must stay minimal but semantically close enough for checker AST matching.
- Macro expansion locations are an intentional edge case; edits can change source ranges observed by tooling.


## Test/Build Signals
- No standalone RUN line; signal comes from consuming tests that include or copy this fixture.
- File size signal: 17 source line(s), useful for spotting accidental truncation in future edits.

