# Research: sources/linux/drivers/scsi/aic7xxx/aicasm/aicasm_macro_gram.y

## Purpose

This file is a small Bison sub-parser for macro invocations in `aicasm`. It parses a macro call, counts actual arguments, verifies that the macro receives the expected number of arguments, and stores replacement text into the macro symbol's formal argument list.

## Important APIs/Data Structures

The parser uses a `%union` with integer values, strings, and symbols. Tokens are `T_SYMBOL` for the macro symbol and `T_ARG` for an argument string captured by the macro scanner. Static `macro_symbol` stores the macro currently being invoked.

The main helper is `add_macro_arg()`, which walks `macro_symbol->info.macroinfo->args` to the requested formal position and duplicates the actual argument text into `replacement_text`.

## Control Flow

The `macrocall` rule expects `T_SYMBOL '(' macro_arglist ')'`. After reading the symbol, it stores it in `macro_symbol`. After parsing the argument list, it compares the macro definition's `narg` against the parsed count. On success, it clears `macro_symbol` and accepts the parse.

`macro_arglist` supports zero arguments, one argument, or comma-separated arguments. It rejects a comma before any argument. Each argument is assigned to the next formal through `add_macro_arg()`. `mmerror()` forwards parser errors to the common fatal `stop()` routine.

## Dependencies

The file includes queue macros, `aicasm.h`, `aicasm_symbol.h`, and `aicasm_insformat.h`. It is generated with Bison using the `mm` prefix, so it depends on the paired macro lexer from `aicasm_macro_scan.l` exposing `mmlex()` and token values.

## Integration Points

Macro expansion code calls this sub-parser when it needs to parse invocation text. The scanner supplies macro names and argument strings, including nested parentheses handling. The macro definitions themselves are created by the main grammar in `aicasm_gram.y`.

## Risks

The parser mutates macro formal argument structures in place, so failed or repeated invocations must ensure stale `replacement_text` does not leak into later expansions. It uses `printf()` for one diagnostic before `stop()`, unlike most other errors that only use `stop()`. Argument count validation distinguishes too few at the end and too many during assignment.

## Test/Build Signals

Build signals include successful Bison generation with the `mm` prefix and compilation alongside the macro scanner. Functional signals include zero-argument macros expanding, exact argument count enforcement, rejection of leading commas, correct preservation of argument text, and clean diagnostics on invalid calls.
