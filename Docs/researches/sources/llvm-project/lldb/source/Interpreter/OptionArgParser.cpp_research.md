# Research: sources/llvm-project/lldb/source/Interpreter/OptionArgParser.cpp

## Purpose
This file implements conversion helpers for command option arguments. It turns strings into booleans, characters, enum values, display formats, script languages, and target addresses.

## Important APIs/Data Structures
Important APIs are `ToBoolean`, `ToChar`, `ToOptionEnum`, `ToFormat`, `ToScriptLanguage`, `ToRawAddress`, `ToAddress`, and internal `DoToAddress`. Address parsing uses `ExecutionContext`, `Target`, `Process`, `StackFrame`, `RegisterContext`, `RegisterValue`, and `EvaluateExpressionOptions`.

## Control Flow
Simple parsers trim or inspect strings and return fail values plus optional success status. Format parsing accepts optional byte-size prefixes and delegates format-name lookup to `FormatManager`. Address parsing tries integer autodetection, hex without prefix, expression evaluation, and finally a regex for `$register`, `$register+offset`, or `symbol+offset`; `ToAddress` additionally calls `Process::FixAnyAddress`.

## Dependencies
The implementation depends on LLDB data formatter, ABI/register/target/value infrastructure, `Status`, `StreamString`, and LLVM string/regex helpers.

## Integration Points
Option groups and command implementations use these helpers when parsing `Options`. Memory, breakpoint, expression, and variable commands rely on the same conversions for consistent diagnostics.

## Risks
Address parsing may evaluate expressions, so it depends on a valid execution context and can have side effects or latency from expression evaluation. Enum parsing accepts prefix matches, which can become ambiguous if enum names share prefixes. The register/symbol plus offset regex is intentionally narrow and may reject expressions users expect to work.

## Test/Build Signals
Tests should cover accepted boolean aliases, invalid enum diagnostics, format names and byte-size prefixes, address literals, register address forms, symbol offsets, and missing target/frame contexts. Build failures likely indicate header/API drift in target or register evaluation classes.
