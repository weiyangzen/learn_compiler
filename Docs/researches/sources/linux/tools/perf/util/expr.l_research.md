# Research: sources/linux/tools/perf/util/expr.l

## Purpose
`expr.l` is the flex scanner for perf metric expressions. It tokenizes numbers, identifiers, operators, keywords, literals, and runtime-substituted symbols for the bison grammar in `expr.y`.

## Important APIs and Data Structures
- The scanner is reentrant, uses the `expr_` prefix, and bridges semantic values through bison's `YYSTYPE`.
- Helper functions include `value`, `str`, `literal`, `nan_value`, and `normalize`.
- Tokens emitted include `NUMBER`, `ID`, `LITERAL`, `D_RATIO`, `MAX`, `MIN`, `IF`, `ELSE`, `SOURCE_COUNT`, `HAS_EVENT`, `STRCMP_CPUID_STR`, `EXPR_ERROR`, and single-character operators.
- `expr_wrap` terminates scanning.

## Control Flow
Flex rules match keywords before general symbols. Numeric text is converted with `strtod`. Symbols are duplicated and normalized: backslash escapes are collapsed and `?` is replaced by `expr_scanner_ctx.runtime`. Literal tokens starting with `#` are evaluated immediately through `expr__get_literal`; in test mode unknown literals become `1` instead of a scanner error. Whitespace or unmatched characters are ignored by the final `.` rule.

## Dependencies
The scanner depends on `expr.h`, generated `expr-bison.h`, Linux compiler annotations, `math.h`, `errno`, allocation/string helpers, and the scanner extra context returned by `expr_get_extra`.

## Integration Points
`expr.c` initializes this scanner with `expr_lex_init_extra` and `expr__scan_string`. The emitted tokens and semantic values are consumed by `expr.y`. Runtime substitution allows metric formulas to refer to generated event names that vary by runtime slot.

## Risks
Token precedence depends on rule order; new keywords must appear before `{symbol}`. `normalize` mutates allocated strings in place and must preserve escaping semantics. The catch-all rule silently ignores unexpected characters, so syntax diagnostics may be delayed or less precise. Literal evaluation in the scanner means scanner context must be correctly initialized.

## Test and Build Signals
Flex generation and parser compilation are required signals. Runtime tests should include escaped symbols, `@`-style PMU names, `?` runtime substitution, scientific notation, `NaN`, literals, and all expression keywords.
