# Research: sources/llvm-project/lldb/source/DataFormatters/TypeSummary.cpp

## Purpose
`TypeSummary.cpp` implements LLDB summary formatters: string-template summaries, C++ callback summaries, script-backed summaries, and bytecode summaries. These produce compact textual descriptions shown beside or instead of raw values.

## Important APIs/Data Structures
- `TypeSummaryOptions` carries language and capping settings.
- `TypeSummaryImpl` stores common flags, summary kind, and pointer-match depth.
- `StringSummaryFormat` parses and evaluates `FormatEntity` expressions, with a one-line children-printing mode.
- `CXXFunctionSummaryFormat` delegates to a compiled callback.
- `ScriptSummaryFormat` calls the target debugger's `ScriptInterpreter`.
- `BytecodeSummaryFormat` runs `FormatterBytecode` and converts the top data-stack element to text.

## Control Flow
String summaries parse their format string at assignment time and format against a `ValueObject`, execution context, and symbol context at use time. One-line string summaries instantiate `ValueObjectPrinter` and print children in compact form. Callback summaries call the stored C++ function and copy the stream output. Script summaries validate target and interpreter availability before invoking `GetScriptedSummary`. Bytecode summaries seed the bytecode interpreter with the target value object, check errors and stack emptiness, then stringify the resulting variant.

## Dependencies
This file depends on `FormatEntity`, `FormatterBytecode`, `ValueObjectPrinter`, `ValueObject`, `Target`, `Debugger`, `ScriptInterpreter`, `StackFrame`, `CompilerType`, `StreamString`, and LLDB public summary enums.

## Integration Points
Summary instances live in `TypeCategoryImpl` summary containers and are selected during `ValueObjectPrinter::GetSummaryFormatter`. They interact with script providers, bytecode formatter infrastructure, and one-line child printing. The descriptions are exposed by formatter commands and category listings.

## Risks
Summary flags control whether raw values and children print, so flag regressions cause visible output changes. Script summaries depend on target debugger scripting state and can fail with missing interpreters. Bytecode summaries trust stack element types and report interpreter errors as summary text. One-line summaries recurse into `ValueObjectPrinter`, so child limits and synthetic child behavior still apply.

## Test/Build Signals
Build signals come from the data formatter library and bytecode formatter linkage. Tests should cover summary-string parsing errors, one-line child output, pointer-match-depth descriptions, callback failures, Python/script summary fallback messages, bytecode stack results, and hide-value/show-children flag interactions.
