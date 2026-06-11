# Research: sources/llvm-project/clang/include/clang/Lex/VariadicMacroSupport.h

Source group: `group-004805-8a6db5c4e391`
Grouped report: `Docs/researches/groups/group-004805-8a6db5c4e391_research.md`

## `sources/llvm-project/clang/include/clang/Lex/VariadicMacroSupport.h`

- **Purpose:** Small support layer for defining and expanding ISO variadic macros, especially `__VA_ARGS__` and `__VA_OPT__`.
- **Important symbols / deps:** `VariadicMacroScopeGuard` temporarily unpoisons `__VA_ARGS__` / `__VA_OPT__` during macro-definition lexing and repoisons them on exit. `VAOptDefinitionContext` tracks nesting of parentheses within a `__VA_OPT__`; `VAOptExpansionContext` extends it with expansion-time metadata such as the current `__VA_OPT__` location, token index before the expansion, stringify/charify state, and placeholder-edge flags.
- **Integration / risks / study notes:** This header exists to isolate tricky state-machine logic from the main preprocessor/macro-expansion code. Correct reset and nesting behavior are essential because `__VA_OPT__` interacts with token pasting and stringification rules. The classes are tightly coupled to `Preprocessor` internals through cached builtin identifiers.
