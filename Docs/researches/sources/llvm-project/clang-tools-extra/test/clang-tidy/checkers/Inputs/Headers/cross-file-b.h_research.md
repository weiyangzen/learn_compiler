# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/Inputs/Headers/cross-file-b.h

## Purpose
This file is a clang-tidy test fixture header/source for cross file b. It provides lightweight declarations that checker tests can include instead of depending on the host system or real third-party libraries.

## Important APIs/Data Structures
- The file is primarily a lit driver or minimal source fixture; its API surface is the declarations and annotations embedded directly in the file.


## Control Flow
- The file is parsed only when included by a checker test; control flow is limited to declarations or tiny definitions needed to form the target AST.


## Dependencies
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.


## Integration Points
- Integrated as an included or copied fixture for nearby clang-tidy lit tests; it is not normally run by itself.


## Risks
- The main risk is weakening the fixture so it no longer covers the behavior implied by its filename and CHECK annotations.


## Test/Build Signals
- No standalone RUN line; signal comes from consuming tests that include or copy this fixture.
- File size signal: 0 source line(s), useful for spotting accidental truncation in future edits.

