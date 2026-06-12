# Research: sources/gcc/libstdc++-v3/include/bits/regex_compiler.h

## Purpose
This header implements the regex compiler: it consumes scanner tokens, validates grammar flags, translates locale-sensitive character semantics, and builds the internal NFA used by `basic_regex`.

## Important APIs and Data Structures
- `__detail::_Compiler<_TraitsT>` is the central recursive-descent parser and NFA builder.
- Parsing helpers include `_M_disjunction`, `_M_alternative`, `_M_term`, `_M_assertion`, `_M_quantifier`, `_M_atom`, and `_M_bracket_expression`.
- `_BracketState` caches the last bracket-expression atom so ranges like `a-z` can be interpreted correctly.
- `_RegexTranslatorBase` and `_RegexTranslator` specializations encapsulate case-folding, collation-aware transforms, and range comparisons.
- Matcher builders `_AnyMatcher`, `_CharMatcher`, and `_BracketMatcher` produce callable predicates stored in automaton match states.
- `_BracketMatcher` stores explicit characters, equivalence classes, transformed ranges, positive class masks, negated class masks, and an optional cache for 7-bit `char`.

## Control Flow
- Construction starts by validating syntax-option flags in `_S_validate`; conflicting grammar selections throw `_S_grammar`.
- The compiler pulls tokens from `_Scanner`, performing recursive-descent parsing according to grammar productions such as disjunction, alternative, term, and atom.
- As syntax constructs are recognized, the compiler pushes and pops `_StateSeq` fragments on `_M_stack` and emits states into `_M_nfa`.
- Specialized insertion helpers choose matcher behavior based on `icase`, `collate`, and ECMAScript-vs-POSIX rules.
- Bracket expressions accumulate members into `_BracketMatcher`, finalize with `_M_ready()`, and then become a predicate-bearing match state in the NFA.

## Dependencies
- Depends on `regex_scanner.h` for tokenization and `regex_automaton.h` for NFA construction.
- Uses `regex_traits`, locale facets, `stack`, `vector`, sorting/unique operations, bitsets, and numerous type traits.
- Includes `bits/regex_compiler.tcc` for the actual parser and matcher-building definitions.

## Integration Points
- `basic_regex::_M_compile` in `regex.h` instantiates `_Compiler` and takes ownership of its NFA result.
- `_BracketMatcher` and translator objects depend directly on `regex_traits` behavior, so locale and trait customization flow through this header.
- The executor eventually consumes the matchers and state structure created here, so parser decisions directly determine runtime behavior.

## Risks
- Grammar handling is split across ECMAScript, basic, extended, grep, egrep, and awk, which increases the chance of mode-specific regressions.
- Comments explicitly note that some collation behavior is not efficiently implementable for arbitrary traits, and `transform_primary` interactions inherit that limitation.
- `_BracketMatcher` uses a debug-only readiness assertion and a 7-bit cache optimization for `char`; incorrect cache invalidation would be subtle.
- Range validation throws `error_range`, collation/class lookup throws regex errors, and counted repetitions can still explode into large automata despite validation.

## Test and Build Signals
- The header suppresses `-Wc++17-extensions` because it uses `if constexpr` internally; build coverage across older standard modes matters.
- Defect-style behaviors are embedded in validation and comments, especially around grammar exclusivity and locale-sensitive matching.
- The paired `regex_compiler.tcc` is where most control flow actually lives, so targeted compiler tests need both parsing and execution assertions.
