# Research: sources/linux/tools/lib/python/kdoc/c_lex.py

## Purpose

`c_lex.py` provides tokenization and balanced-delimiter matching helpers for kernel-doc C parsing and transformations. It converts C-like source text into reusable tokens, hides private struct sections, supports macro argument substitution, and replaces nested constructs that normal Python regex cannot match reliably.

## Important APIs and Data Structures

Key classes are `CToken`, `CTokenizer`, `CTokenArgs`, and `CMatch`. `CToken` defines token-kind constants and name conversion helpers. `RE_SCANNER_LIST`, `fill_re_scanner()`, `RE_CONT`, `RE_COMMENT_START`, and `RE_SCANNER` define the lexical scanner. `tokenizer_set_log()` adapts module logging. `CTokenizer` stores token lists and stringifies them. `CTokenArgs` maps replacement backreferences to parsed delimiter groups. `CMatch` implements `search()` and `sub()` over balanced blocks.

## Control Flow

Tokenization removes continuation lines, scans source with named regex groups, tracks bracket/parenthesis/brace levels, and yields `CToken` objects. Stringification skips comments and suppresses regions between `private:` and `public:` comments. `CMatch` first finds a name matching its regex, waits for the configured opening delimiter, tracks matching end delimiters by token levels, and yields or replaces complete balanced ranges.

## Dependencies

The file depends on `logging`, `re`, `copy.copy`, and `KernRe` from `.kdoc_re`.

## Integration Points

`kdoc_files.py` imports transformations that likely build on these lexer helpers. The module supports kernel-doc parser transformations for constructs such as struct groups and macro-like declarations.

## Risks

The lexer is regex-based and not a full C parser, so unusual preprocessor or declaration syntax can stress token boundaries. `CTokenArgs.groups()` raises for invalid greedy backrefs or unsupported bracket argument extraction. Balanced matching silently ignores some malformed delimiter sequences because such source would not compile.

## Test and Build Signals

Signals include stable token streams for C comments, strings, chars, numbers, operators, declarations, and preprocessor lines; private/public sections being hidden correctly; nested macro substitutions preserving token levels; and warnings for unmatched final delimiters.
