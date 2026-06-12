# Research: sources/linux/drivers/scsi/aic7xxx/aicasm/aicasm_macro_scan.l

## Purpose

This file is the Flex scanner used by the `aicasm` macro invocation sub-parser. It recognizes macro names, captures actual argument text, handles nested parentheses inside arguments, and returns `T_SYMBOL`, `T_ARG`, comma, open paren, and close paren tokens for `aicasm_macro_gram.y`.

## Important APIs/Data Structures

The scanner uses `string_buf` as a fixed-size argument capture buffer, `string_buf_ptr` as its write cursor, `parren_count` to track nested parentheses, `mmlineno` for line counting, and `buf` for diagnostic text. The `ARGLIST` start condition is active while scanning macro arguments.

Token patterns include `WORD` for macro names, `SPACE` for whitespace, and `MCARG` for argument chunks excluding comma, parentheses, and whitespace.

## Control Flow

In the initial state, a `WORD` followed by `(` is treated as a macro invocation. The scanner resolves the word with `symtable_get()`, verifies the symbol is a `MACRO`, pushes the parenthesis back, initializes `parren_count`, enters `ARGLIST`, and returns `T_SYMBOL`.

Inside `ARGLIST`, whitespace is skipped. The first `(` returns an open paren token; nested parentheses are appended to the current argument. On `)`, if an argument has been accumulated at the outer level, the scanner returns `T_ARG` and pushes the `)` back so the parser can then consume the closing token. If no argument text is pending, it returns `)` and exits `ARGLIST`. Commas use the same pushback strategy: pending argument text is returned first, then the comma is returned on rescan. Argument chunks append directly to `string_buf`.

Newlines increment `mmlineno`, carriage returns are ignored, and any unexpected character triggers `stop()`. `mmwrap()` treats EOF during a macro call as fatal.

## Dependencies

The scanner includes queue macros, `aicasm.h`, `aicasm_symbol.h`, and the generated `aicasm_macro_gram.h`. It depends on `symtable_get()`, symbol type definitions, `mmlval`, and the common `stop()` function.

## Integration Points

This scanner is generated with Flex using the `-Pmm` prefix, matching the Bison macro parser. It is used during macro expansion rather than as the main assembler scanner. The argument replacement text it captures is consumed by `aicasm_macro_gram.y`.

## Risks

`string_buf` is fixed at 4096 bytes and the scanner does not show explicit bounds checks while appending argument text, so very large macro arguments could overflow. The scanner strips whitespace between argument chunks in `ARGLIST`, which may affect macros that expect exact spacing. Parenthesis handling is intentionally manual and depends on `unput()` behavior. The spelling `parren_count` is harmless but indicates this state is local and easy to mishandle in future edits.

## Test/Build Signals

Build signals include successful Flex generation with the `mm` prefix and compilation with the macro parser header. Functional signals include recognizing only defined macro symbols as invocations, preserving nested parenthesized argument text, returning commas and closing parentheses in parser-friendly order, rejecting invalid characters, and reporting EOF inside a macro call.
