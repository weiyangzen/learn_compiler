# Research: sources/linux/scripts/kconfig/preprocess.h

## Purpose
`preprocess.h` declares the Kconfig preprocessor interface used by the parser and lexer.

## Important APIs/Data Structures
It defines `enum variable_flavor` with `VAR_SIMPLE`, `VAR_RECURSIVE`, and `VAR_APPEND`, forward-declares `struct gstr`, and exposes `env_write_dep()`, `variable_add()`, `variable_all_del()`, `expand_dollar()`, and `expand_one_token()`.

## Control Flow
The header has no control flow. It defines the contract that assignment parsing uses to create variables and that lexical expansion uses to consume `$(` references and expanded tokens.

## Dependencies
The header is intentionally minimal and only requires consumers to understand `struct gstr` from the broader Kconfig utility layer.

## Integration Points
`parser.y` uses `variable_add()` for `=`, `:=`, and `+=` statements and calls cleanup after parsing. The lexer/preprocessor path uses expansion functions while tokenizing Kconfig input. `conf_parse()` calls `env_write_dep()` to encode environment-sensitive dependencies in generated command metadata.

## Risks
The enum values are semantic, not cosmetic: changing them affects parser actions and expansion timing. Because `expand_dollar()` and `expand_one_token()` return allocated strings, callers must preserve the ownership contract.

## Test/Build Signals
Compilation of parser and lexer objects validates the declaration boundary. Preprocess unit tests provide behavioral coverage for all variable flavors and expansion helpers.
