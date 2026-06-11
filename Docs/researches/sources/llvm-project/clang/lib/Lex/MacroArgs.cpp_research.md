# Research: sources/llvm-project/clang/lib/Lex/MacroArgs.cpp

Source group: `group-004947-a52749ea9cad`
Grouped report: `Docs/researches/groups/group-004947-a52749ea9cad_research.md`

## `sources/llvm-project/clang/lib/Lex/MacroArgs.cpp`
Purpose: implements `MacroArgs`, the preprocessor-side container for actual macro invocation arguments, including unexpanded token storage, cached pre-expanded arguments, and `#` / `#@` stringification.

Important symbols and behavior:
- `MacroArgs::create` reuses nodes from `Preprocessor::MacroArgCache` when possible, otherwise allocates trailing `Token` storage with `safe_malloc` and placement `new`.
- `destroy` does not free memory; it clears cached expansion vectors and returns the object to the preprocessor freelist.
- `deallocate` is the real destructor/free path used by `Preprocessor` freelist management.
- `getUnexpArgument` walks EOF-delimited trailing token storage to locate the Nth argument.
- `ArgNeedsPreexpansion` is intentionally conservative: any identifier with a macro definition forces pre-expansion.
- `getPreExpArgument` temporarily enters macro-argument pre-expansion mode, pushes a fake token stream with `EnterTokenStream`, lexes until EOF, then manually unwinds lexer/caching state.
- `StringifyArgument` implements C99 macro stringification rules, including whitespace normalization, literal escaping, invalid trailing backslash diagnosis, and MSVC charize handling.

Dependencies:
- Tight coupling with `Preprocessor` lexer stack/caching state and diagnostics.
- Uses `MacroInfo` for parameter count / variadic checks.
- Relies on `Token` being trivially copyable/destructible for trailing-storage and `free(this)` lifetime rules.

Integration role:
- Central glue between macro invocation parsing and macro replacement expansion.
- Feeds both ordinary macro substitution and special operators like `#` and `#@`.

Risks:
- Manual memory/lifetime handling is fragile; correctness depends on trivial `Token` semantics and balanced lexer-stack cleanup.
- `getPreExpArgument` mutates global preprocessor state; bugs here can leak caching/lexer-stack corruption across later lexing.
- EOF-delimited argument layout means malformed storage or bad bounds logic would misparse subsequent arguments.

Study notes:
- Trace `create`/`destroy`/`deallocate` together; this is a cache-reuse design, not RAII ownership.
- For macro semantics, study `StringifyArgument` and `getPreExpArgument` first; they encode the nontrivial language rules.
