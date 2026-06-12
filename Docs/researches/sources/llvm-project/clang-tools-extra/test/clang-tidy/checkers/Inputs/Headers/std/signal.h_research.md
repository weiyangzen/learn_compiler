# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/Inputs/Headers/std/signal.h

## Purpose
This file is a clang-tidy test fixture header/source for signal. It provides lightweight declarations that checker tests can include instead of depending on the host system or real third-party libraries.

## Important APIs/Data Structures
- Key declarations: typedef void (*sighandler_t)(int);
- Callable/tested functions or methods: void, _sig_ign, _sig_dfl, _sig_err, signal
- Preprocessor fixtures: #define _SIGNAL_H_, #define SIGINT 1, #define SIG_IGN _sig_ign, #define SIG_DFL _sig_dfl, #define SIG_ERR _sig_err


## Control Flow
- The file is parsed only when included by a checker test; control flow is limited to declarations or tiny definitions needed to form the target AST.


## Dependencies
- Depends on sibling Inputs fixtures from the provided clang-tools-extra test subtree.


## Integration Points
- Integrated as an included or copied fixture for nearby clang-tidy lit tests; it is not normally run by itself.


## Risks
- This mock system/STL header must stay minimal but semantically close enough for checker AST matching.
- Macro expansion locations are an intentional edge case; edits can change source ranges observed by tooling.


## Test/Build Signals
- No standalone RUN line; signal comes from consuming tests that include or copy this fixture.
- File size signal: 25 source line(s), useful for spotting accidental truncation in future edits.

