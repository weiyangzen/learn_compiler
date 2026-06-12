# Research: sources/gcc/libstdc++-v3/include/bits/regex_scanner.h

## Purpose
This header tokenizes regex pattern text for the compiler. It isolates grammar-specific lexical rules, escape decoding, and bracket/brace submodes so the parser can operate on structured tokens instead of raw characters.

## Important APIs and Data Structures
- `_ScannerBase::_TokenT` enumerates token kinds such as ordinary characters, escapes, backreferences, grouping delimiters, bracket/interval markers, character class names, alternation, closures, anchors, and EOF.
- `_ScannerBase::_StateT` tracks whether scanning is in normal mode, inside `{...}`, or inside `[...]`.
- `_Scanner<_CharT>` stores the current and end pointers, current token, current token value string, active locale facet, and scanner state.
- Grammar-dependent tables include `_M_token_tbl`, `_M_ecma_escape_tbl`, `_M_awk_escape_tbl`, and special-character sets for ECMAScript/basic/extended grammars.

## Control Flow
- Construction selects escape and special-character tables based on syntax flags.
- `_M_advance()` moves to the next token and updates `_M_token` plus `_M_value`.
- Tokenization dispatches by state to `_M_scan_normal`, `_M_scan_in_bracket`, or `_M_scan_in_brace`.
- Escape handling is grammar-specific through `_M_eat_escape_ecma`, `_M_eat_escape_posix`, and `_M_eat_escape_awk`.
- Character-class-like constructs within brackets are parsed by `_M_eat_class`.

## Dependencies
- Uses `regex_constants::syntax_option_type`, locale/ctype facilities, and string storage for token payloads.
- Includes `bits/regex_scanner.tcc` where the scanning logic is implemented.

## Integration Points
- `_Compiler` consumes `_Scanner` tokens to drive recursive-descent parsing.
- Syntax-option flags from `regex_constants.h` decide lexical meaning, especially for escapes, alternation, and bracket semantics.
- The scanner is the first stage in the regex pipeline, so every public `basic_regex` compilation path depends on it indirectly.

## Risks
- Lexical rules vary by grammar family, which means the same pattern text can intentionally tokenize differently depending on flags.
- The scanner stores mutable state such as `_M_at_bracket_start`, so bracket edge cases are easy places for regressions.
- A comment notes the token and escape tables should become static at the next ABI change, implying current representation is constrained by compatibility.
- Any mismatch between token payloads and compiler expectations can cascade into confusing parse errors.

## Test and Build Signals
- The scanner is entirely internal and template-based, with implementation in `regex_scanner.tcc`.
- Coverage should emphasize grammar mode differences, nested bracket/brace parsing, and escape decoding.
- Because token values are stored as strings, tests should validate both token kind and extracted payload for numeric escapes, class names, and lookahead markers.
